CCNA VLAN & STP Lab – Cisco Packet Tracer Uygulaması

Bu proje, Cisco Packet Tracer ortamında VLAN, TRUNK ve Spanning Tree Protocol (STP) yapılandırmalarını uygulamalı olarak gerçekleştirir. BTK Akademi – CCNA Lab 06 ödevi kapsamında yapılmıştır.

Amaç

Bu lab çalışmasının amacı:

VLAN segmentasyonu ile ağ katmanlarını ayırmak

Trunk bağlantılarla VLAN’lar arası yönlendirme sağlamak

STP protokolü ile döngüleri (loop) önlemek ve ağın ana switch’ini (root switch) belirlemek

Rapid-PVST protokolü ile ağın daha hızlı tepki vermesini sağlamak

PortFast ve BPDU Guard ile kullanıcı portlarında bekleme süresini kaldırmak ve güvenlik önlemi almak

Kullanılan Cihazlar

Üç adet Cisco 2960 switch (SW1, SW2, SW3), iki adet PC ve iki adet laptop kullanılmıştır.
Simülasyon Cisco Packet Tracer programında yapılmıştır.

Yapılan Yapılandırmalar

Öncelikle tüm switchlerde VLAN 5 ve VLAN 6 oluşturulmuştur. VLAN 5 PC’ler için, VLAN 6 laptoplar içindir.

Trunk bağlantılar:
Switchler arası bağlantı yapılan portlar trunk moda alınmıştır.

Access bağlantılar:
PC’lerin bağlı olduğu portlar access moda alınıp VLAN 5’e, laptopların bağlı olduğu portlar VLAN 6’ya atanmıştır.

IP adresleri manuel olarak verilmiştir:
PC1’e 192.168.5.4,
PC2’ye 192.168.5.5,
Laptop1’e 192.168.6.4,
Laptop2’ye 192.168.6.5 adresi verilmiştir.

Gateway adresi olarak VLAN’a uygun 192.168.5.1 ve 192.168.6.1 atanmıştır.

Ping testi başarıyla gerçekleştirilmiştir:
PC1 → PC2 ve
Laptop1 → Laptop2 arasında ping atılmış ve başarıyla ulaşılmıştır.

STP Yapılandırması

İlk aşamada “show spanning-tree” komutu ile root switch’in kim olduğu kontrol edilmiştir.
SW1’in root switch olmadığı görülünce, SW1’e spanning-tree vlan 1-100 root primary komutu girilerek root switch olarak atanmıştır.

Bu işlemden sonra show spanning-tree çıktısında “This bridge is the root” ifadesi gözlemlenmiştir.

Tüm switchlerde spanning-tree mode rapid-pvst komutu uygulanarak STP protokolü Rapid PVST moduna geçirilmiştir.

Ardından, access portlara aşağıdaki iki komut uygulanmıştır:
spanning-tree portfast
spanning-tree bpduguard enable

Bu komutlar her bir access porta ayrı ayrı uygulanmıştır.

PortFast: STP’nin portları dinleme ve öğrenme modunda beklemesini engeller, portu doğrudan forwarding moda alır.
BPDU Guard: Kullanıcı portuna başka bir switch takılmasını engeller. Switch tespit edilirse port shutdown olur.

Test ve Sonuç

Tüm yapılandırmalar tamamlandıktan sonra:

– PC1 ve PC2 arasında ping testi başarılı
– Laptop1 ve Laptop2 arasında ping testi başarılı
– SW1 root switch olarak doğrulandı
– Tüm switchlerde rapid-pvst aktif hale getirildi
– PortFast ve BPDU Guard yapılandırmaları yapıldı

Bu lab uygulaması, STP yapılandırması ve VLAN ayrımı ile gerçek hayatta karşılaşılabilecek temel bir ağ segmentasyonunu simüle etmektedir.
