# VPP API Report

<details>
<summary><h2>VPP API files</h2></summary>

```
  #  │          API          │ VERSION │   CRC    │  PATH   │ IMPORTS │ MESSAGES │ TYPES │ RP CS │ OPTIONS 
─────┼───────────────────────┼─────────┼──────────┼─────────┼─────────┼──────────┼───────┼───────┼─────────
   1 │ abf                   │ 1.0.0   │ f2367b47 │ plugins │       3 │       10 │     2 │     5 │         
   2 │ acl                   │ 2.0.1   │ 5133bba0 │ plugins │       4 │       42 │     - │    21 │         
   3 │ acl_types             │ 1.0.0   │ 878da4fa │ plugins │       2 │        - │     3 │     - │         
   4 │ adl                   │ 1.0.1   │ b752b7a2 │ plugins │       1 │        4 │     - │     2 │         
   5 │ af_packet             │ 2.0.0   │ 5b12de21 │ plugins │       2 │       12 │     2 │     6 │         
   6 │ af_xdp                │ 1.2.0   │ 233adfe  │ plugins │       1 │        6 │     2 │     3 │         
   7 │ arp                   │ 1.0.0   │ b57796ae │ core    │       3 │        8 │     1 │     4 │         
   8 │ arping                │ 1.0.0   │ 8b2c8f39 │ plugins │       3 │        4 │     - │     2 │         
   9 │ auto_sdl              │ 1.0.0   │ 434063e5 │ plugins │       - │        2 │     - │     1 │         
  10 │ bfd                   │ 2.0.0   │ 23f9c6f3 │ plugins │       2 │       37 │     1 │    18 │         
  11 │ bier                  │ 1.2.1   │ 8d1cd497 │ core    │       2 │       22 │     2 │    11 │         
  12 │ bond                  │ 2.1.0   │ a03f5330 │ core    │       2 │       24 │     2 │    12 │         
  13 │ bpf_trace_filter      │ 0.1.0   │ b682a79a │ plugins │       - │        4 │     - │     2 │         
  14 │ cdp                   │ 1.0.0   │ 8cfa825e │ plugins │       - │        2 │     - │     1 │         
  15 │ classify              │ 3.1.0   │ 92a4f2c8 │ core    │       1 │       44 │     3 │    22 │         
  16 │ cnat                  │ 1.0.0   │ c121e90a │ plugins │       6 │       26 │    11 │    13 │         
  17 │ crypto                │ 1.0.1   │ 2a68080c │ core    │       - │        6 │     2 │     3 │         
  18 │ crypto_sw_scheduler   │ 1.1.0   │ f4b02951 │ plugins │       - │        2 │     - │     1 │         
  19 │ ct6                   │ 1.0.0   │ 5c824a95 │ plugins │       1 │        2 │     - │     1 │         
  20 │ ddos_filter           │ 1.0.0   │ 692e6691 │ plugins │       2 │       20 │     4 │    10 │         
  21 │ det44                 │ 1.0.0   │ 6d6e88dd │ plugins │       3 │       38 │     - │    19 │         
  22 │ dev                   │ 0.0.1   │ 86eacf88 │ core    │       - │        8 │     2 │     4 │         
  23 │ dhcp                  │ 3.0.1   │ c519013a │ plugins │       3 │       31 │     9 │    14 │         
  24 │ dhcp6_ia_na_client_cp │ 1.0.1   │ 6e8abdfb │ plugins │       1 │        2 │     - │     1 │         
  25 │ dhcp6_pd_client_cp    │ 2.0.0   │ d4418668 │ plugins │       2 │        4 │     - │     2 │         
  26 │ dns                   │ 1.0.0   │ 269575cd │ plugins │       - │        8 │     - │     4 │         
  27 │ dslite                │ 1.0.0   │ 1afa049b │ plugins │       2 │       12 │     - │     6 │         
  28 │ ethernet_types        │ 1.0.0   │ f24103d6 │ core    │       - │        - │     1 │     - │         
  29 │ feature               │ 1.0.2   │ 30d6f180 │ core    │       1 │        4 │     - │     2 │         
  30 │ fib                   │ 1.0.0   │ 4ef4abc1 │ core    │       2 │        4 │     1 │     2 │         
  31 │ fib_types             │ 2.0.1   │ 21fd785b │ core    │       1 │        - │     6 │     - │         
  32 │ flow                  │ 1.0.5   │ 2e3ba88e │ core    │       4 │       24 │     - │    12 │         
  33 │ flow_types            │ 0.0.4   │ 5657caac │ core    │       2 │        - │    27 │     - │         
  34 │ flowprobe             │ 2.1.0   │ 72c9c142 │ plugins │       1 │       12 │     4 │     6 │         
  35 │ gateway               │ 0.0.1   │ 84648166 │ plugins │       3 │        4 │     1 │     2 │         
  36 │ geneve                │ 2.1.0   │ e3dbb8a3 │ plugins │       3 │        8 │     - │     4 │         
  37 │ graph                 │ 1.0.0   │ a0b3fd1c │ plugins │       - │        3 │     1 │     1 │         
  38 │ gre                   │ 2.2.0   │ 1bfeec2  │ plugins │       3 │       13 │     3 │     5 │         
  39 │ gso                   │ 1.0.0   │ 81a73026 │ core    │       1 │        2 │     - │     1 │         
  40 │ gtpu                  │ 2.1.0   │ dbbb4325 │ plugins │       2 │       18 │     4 │     9 │         
  41 │ http_static           │ 2.5.0   │ 293f6ad8 │ plugins │       - │        8 │     - │     4 │         
  42 │ idpf                  │ 1.0.0   │ 48384ea8 │ plugins │       1 │        4 │     - │     2 │         
  43 │ igmp                  │ 1.0.0   │ 95a4ff29 │ plugins │       2 │       19 │     4 │     9 │         
  44 │ ikev2                 │ 1.0.1   │ 4cae8919 │ plugins │       3 │       68 │     - │    34 │         
  45 │ ikev2_types           │ 1.0.0   │ 67a53a36 │ plugins │       2 │        - │    16 │     - │         
  46 │ interface             │ 3.2.5   │ 98d849f6 │ core    │       3 │       80 │     - │    39 │         
  47 │ interface_input       │ 0.0.1   │ 685eb5e0 │ plugins │       2 │        2 │     - │     1 │         
  48 │ interface_types       │ 1.0.0   │ 7f2ba79a │ core    │       - │        - │     8 │     - │         
  49 │ ioam_cache            │ 1.0.0   │ d0a0cf20 │ plugins │       - │        2 │     - │     1 │         
  50 │ ioam_export           │ 1.0.0   │ 26bebf64 │ plugins │       1 │        2 │     - │     1 │         
  51 │ ioam_vxlan_gpe        │ 1.0.0   │ b49eb0b9 │ plugins │       1 │       12 │     - │     6 │         
  52 │ ip                    │ 3.2.0   │ c55aec44 │ core    │       5 │       95 │    10 │    47 │         
  53 │ ip6_dad               │ 1.0.0   │ f43fb69c │ core    │       2 │        7 │     1 │     3 │         
  54 │ ip6_nd                │ 1.1.0   │ 5f19a809 │ core    │       2 │       17 │     2 │     8 │         
  55 │ ip_neighbor           │ 1.0.1   │ 36db39bd │ core    │       3 │       20 │     3 │     9 │         
  56 │ ip_session_redirect   │ 0.3.0   │ 54be863a │ plugins │       3 │        8 │     - │     4 │         
  57 │ ip_types              │ 3.0.0   │ fee023ed │ core    │       - │        - │    19 │     - │         
  58 │ ipfix_export          │ 2.0.3   │ 63e0810a │ core    │       1 │       19 │     - │     9 │         
  59 │ ipip                  │ 2.0.2   │ 4609caba │ plugins │       3 │       10 │     1 │     5 │         
  60 │ ipsec                 │ 5.0.2   │ 8d9c3489 │ core    │       4 │       60 │     2 │    30 │         
  61 │ ipsec_types           │ 3.0.1   │ 9b9b8bc  │ core    │       3 │        - │    12 │     - │         
  62 │ l2                    │ 3.3.0   │ 1a53d6cc │ core    │       3 │       72 │     7 │    35 │         
  63 │ l2tp                  │ 2.0.0   │ 256cef81 │ plugins │       3 │       10 │     1 │     5 │         
  64 │ l3xc                  │ 1.0.1   │ 520bfc6e │ plugins │       3 │        8 │     1 │     4 │         
  65 │ lacp                  │ 2.0.0   │ e1609dab │ plugins │       2 │        2 │     - │     1 │         
  66 │ lb                    │ 1.3.0   │ ee873468 │ plugins │       3 │       28 │     - │    14 │         
  67 │ lb_types              │ 1.0.0   │ a59f305c │ plugins │       1 │        - │     7 │     - │         
  68 │ lcp                   │ 1.0.0   │ 68b5c2b5 │ plugins │       1 │       31 │     1 │    15 │         
  69 │ lisp                  │ 2.0.0   │ cb04530f │ plugins │       4 │       60 │     2 │    30 │         
  70 │ lisp_gpe              │ 2.0.0   │ 92611b0  │ plugins │       4 │       20 │     3 │    10 │         
  71 │ lisp_types            │ 1.0.0   │ f05d92a6 │ plugins │       3 │        - │     8 │     - │         
  72 │ lldp                  │ 2.0.0   │ d541380d │ plugins │       2 │        7 │     2 │     3 │         
  73 │ mactime               │ 2.0.0   │ c72e296e │ plugins │       2 │        7 │     2 │     3 │         
  74 │ map                   │ 4.2.1   │ d1f7f56c │ plugins │       2 │       32 │     - │    16 │         
  75 │ mdata                 │ 0.1.0   │ 5bd69477 │ plugins │       1 │        2 │     - │     1 │         
  76 │ memclnt               │ 2.2.0   │ bb41061e │ core    │       - │       32 │     2 │    18 │         
  77 │ memif                 │ 3.1.0   │ d48ac702 │ plugins │       2 │       14 │     2 │     7 │         
  78 │ mfib_types            │ 1.0.0   │ d2b57aaf │ core    │       2 │        - │     3 │     - │         
  79 │ mpls                  │ 1.1.1   │ df2aeee2 │ core    │       3 │       18 │     3 │     9 │         
  80 │ mss_clamp             │ 1.0.0   │ ea8186c0 │ plugins │       1 │        5 │     1 │     2 │         
  81 │ nat                   │ 0.0.1   │ 31e543b8 │ plugins │       2 │        6 │     - │     3 │         
  82 │ nat44_ed              │ 5.5.0   │ 6f9bc302 │ plugins │       3 │       75 │     2 │    37 │         
  83 │ nat44_ei              │ 1.1.1   │ 88c1fd79 │ plugins │       3 │       80 │     1 │    39 │         
  84 │ nat64                 │ 1.0.0   │ fbd06e33 │ plugins │       3 │       26 │     - │    13 │         
  85 │ nat66                 │ 1.0.0   │ a6343f71 │ plugins │       3 │       10 │     - │     5 │         
  86 │ nat_types             │ 0.0.1   │ 2ca9110f │ plugins │       - │        - │     3 │     - │         
  87 │ netmap                │ 1.0.0   │ 40e7a84f │ plugins │       - │        4 │     - │     2 │         
  88 │ npol                  │ 0.1.0   │ 79451d1  │ plugins │       2 │       22 │    15 │    11 │         
  89 │ npt66                 │ 0.0.1   │ 4e353b99 │ plugins │       2 │        2 │     - │     1 │         
  90 │ nsh                   │ 1.0.0   │ c2f3127d │ plugins │       1 │        8 │     - │     4 │         
  91 │ nsim                  │ 2.2.1   │ 3b179b8f │ plugins │       1 │        8 │     - │     4 │         
  92 │ oddbuf                │ 0.1.0   │ 3a1a2c50 │ plugins │       1 │        2 │     - │     1 │         
  93 │ one                   │ 2.0.0   │ 9f64600e │ plugins │       4 │      108 │     5 │    54 │         
  94 │ p2p_ethernet          │ 1.0.0   │ 3cfe55da │ plugins │       2 │        4 │     - │     2 │         
  95 │ pci_types             │ 1.0.0   │ 5d418665 │ core    │       - │        - │     1 │     - │         
  96 │ pg                    │ 2.1.0   │ eae14b90 │ core    │       1 │       14 │     2 │     7 │         
  97 │ ping                  │ 0.1.0   │ 5b568e46 │ plugins │       2 │        3 │     - │     1 │         
  98 │ pipe                  │ 1.0.1   │ c159134a │ plugins │       1 │        6 │     - │     3 │         
  99 │ pnat                  │ 0.1.1   │ 54bc8e17 │ plugins │       2 │       18 │     4 │     8 │         
 100 │ policer               │ 3.0.0   │ 5b7970e4 │ plugins │       2 │       27 │     - │    14 │         
 101 │ policer_types         │ 1.0.0   │ 5838c08b │ plugins │       - │        - │     6 │     - │         
 102 │ pot                   │ 1.0.0   │ a9d8e55c │ plugins │       - │        8 │     - │     4 │         
 103 │ pp2                   │ 1.0.0   │ d7ab5bd7 │ plugins │       1 │        4 │     - │     2 │         
 104 │ pppoe                 │ 2.0.0   │ ec9e86bf │ plugins │       3 │        6 │     - │     3 │         
 105 │ punt                  │ 2.2.1   │ 24d11934 │ core    │       1 │       10 │     7 │     5 │         
 106 │ pvti                  │ 0.0.1   │ b319860  │ plugins │       2 │        6 │     1 │     3 │         
 107 │ qos                   │ 1.1.1   │ 7b7b5955 │ core    │       2 │       19 │     6 │     9 │         
 108 │ rd_cp                 │ 1.0.1   │ 871c3bee │ core    │       1 │        2 │     - │     1 │         
 109 │ rdma                  │ 4.0.0   │ c6851367 │ plugins │       1 │       12 │     3 │     6 │         
 110 │ sasc                  │ 0.0.0   │ 0        │ plugins │       - │        - │     - │     - │         
 111 │ selog                 │ 0.0.0   │ 58ce3561 │ plugins │       - │       10 │     - │     5 │         
 112 │ session               │ 4.0.3   │ 85f82b54 │ core    │       2 │       40 │     5 │    20 │         
 113 │ sfdp                  │ 1.1.0   │ 83088815 │ core    │       2 │       32 │     1 │    16 │         
 114 │ sfdp_types            │ 1.0.0   │ 7f073ce3 │ core    │       1 │        - │     8 │     - │         
 115 │ sflow                 │ 0.1.0   │ 273ad146 │ plugins │       1 │       24 │     - │    12 │         
 116 │ snort                 │ 1.1.0   │ 9826183c │ plugins │       2 │       41 │     2 │    17 │         
 117 │ span                  │ 2.0.0   │ 34ee02b  │ core    │       1 │        4 │     1 │     2 │         
 118 │ sr                    │ 2.1.0   │ 23e3f650 │ core    │       3 │       32 │     3 │    16 │         
 119 │ sr_mobile             │ 0.1.0   │ 2a93fd77 │ plugins │       5 │        4 │     - │     2 │         
 120 │ sr_mobile_types       │ 0.1.0   │ 7afa7d45 │ plugins │       - │        - │     1 │     - │         
 121 │ sr_mpls               │ 3.0.0   │ 156edb17 │ plugins │       3 │       10 │     - │     5 │         
 122 │ sr_pt                 │ 1.0.0   │ 1fddedad │ core    │       1 │        6 │     - │     3 │         
 123 │ sr_types              │ 1.0.0   │ 7955bd50 │ core    │       - │        - │     3 │     - │         
 124 │ stn                   │ 2.0.0   │ 9cfaef64 │ plugins │       2 │        4 │     - │     2 │         
 125 │ svs                   │ 1.0.0   │ 816cf275 │ plugins │       2 │       10 │     - │     5 │         
 126 │ syslog                │ 1.0.0   │ 5ad12a74 │ core    │       1 │        8 │     1 │     4 │         
 127 │ tapv2                 │ 4.0.0   │ c2f80dc7 │ plugins │       3 │        8 │     1 │     4 │         
 128 │ tcp                   │ 2.0.0   │ 93d07485 │ core    │       1 │        2 │     - │     1 │         
 129 │ tcp_check             │ 0.0.1   │ 23a387df │ plugins │       2 │        2 │     1 │     1 │         
 130 │ teib                  │ 1.0.0   │ 14ded985 │ core    │       2 │        4 │     1 │     2 │         
 131 │ tls_openssl           │ 2.0.0   │ 7386fbcd │ plugins │       - │        2 │     - │     1 │         
 132 │ tm                    │ 0.1.0   │ ec96e6f1 │ core    │       - │       26 │     - │    13 │         
 133 │ trace                 │ 1.0.0   │ 397cbf90 │ plugins │       - │        6 │     - │     3 │         
 134 │ tracedump             │ 0.2.0   │ 56abf80a │ plugins │       - │       17 │     1 │     8 │         
 135 │ tracenode             │ 0.1.0   │ dbc1eb27 │ plugins │       1 │        2 │     - │     1 │         
 136 │ tracepath             │ 0.0.1   │ a7af83d4 │ plugins │       - │        2 │     1 │     1 │         
 137 │ tunnel_types          │ 1.0.1   │ 882f6758 │ core    │       2 │        - │     4 │     - │         
 138 │ udp                   │ 1.1.0   │ 6804c5af │ core    │       1 │        8 │     3 │     4 │         
 139 │ udp_ping              │ 3.0.0   │ 16d961db │ plugins │       1 │        4 │     - │     2 │         
 140 │ urpf                  │ 1.0.0   │ 88759016 │ plugins │       3 │        6 │     1 │     3 │         
 141 │ vhost_user            │ 4.1.1   │ d49ae8cd │ plugins │       3 │       12 │     - │     6 │         
 142 │ virtio                │ 3.0.0   │ a507d784 │ core    │       3 │        8 │     1 │     4 │         
 143 │ virtio_types          │ 1.0.0   │ 7a70a44e │ core    │       - │        - │     2 │     - │         
 144 │ vlib                  │ 1.0.0   │ 54818827 │ core    │       - │       18 │     2 │     9 │         
 145 │ vmxnet3               │ 1.2.0   │ 609454ea │ plugins │       2 │        8 │     2 │     4 │         
 146 │ vpe                   │ 1.7.0   │ bbfa7484 │ core    │       1 │        6 │     - │     3 │         
 147 │ vpe_types             │ 1.0.0   │ 5f754a1c │ core    │       - │        - │     4 │     - │         
 148 │ vrrp                  │ 1.1.1   │ 674aea12 │ plugins │       3 │       21 │     7 │    10 │         
 149 │ vxlan                 │ 2.1.0   │ 95381587 │ plugins │       2 │       14 │     - │     7 │         
 150 │ vxlan_gpe             │ 2.1.0   │ 3bc06278 │ plugins │       2 │       10 │     - │     5 │         
 151 │ vxlan_gpe_ioam_export │ 1.0.0   │ 26bebf64 │ plugins │       1 │        2 │     - │     1 │         
 152 │ wireguard             │ 1.4.0   │ 709f48a6 │ plugins │       2 │       21 │     4 │    10 │         
```

</details>

<details>
<summary><h2>Changes since latest VPP release</h2></summary>

```
Listing 63 differences:
 - [Version] Schema version is different: 26.10-release vs 27.02-rc0~1681-g11f1bdf7c
 - [FilesCount] Total file count increased from 151 to 152
 - [FileAdded] File added: ddos_filter
 bfd
 - [FileMoved] File moved from core/bfd.api.json to plugins/bfd.api.json
 ikev2
 - [FileCRC] File CRC changed from 0x934066d2 to 0x4cae8919
 - [FileContentsChanged] Number of Messages has increased from 60 to 68
 - [MessageAdded] Message added: ikev2_set_ike_sa_lifetime_reply
 - [MessageAdded] Message added: ikev2_set_local_cert_reply
 - [MessageAdded] Message added: ikev2_initiate_rekey_ike_sa_reply
 - [MessageAdded] Message added: ikev2_set_local_cert
 - [MessageAdded] Message added: ikev2_set_ike_sa_lifetime
 - [MessageAdded] Message added: ikev2_profile_set_auth_ca_reply
 - [MessageAdded] Message added: ikev2_initiate_rekey_ike_sa
 - [MessageAdded] Message added: ikev2_profile_set_auth_ca
 lb
 - [FileVersion] File version changed from 1.2.0 to 1.3.0
 - [FileCRC] File CRC changed from 0xac602d7b to 0xee873468
 - [FileContentsChanged] Number of Messages has increased from 26 to 28
 - [FileContentsChanged] Number of Enums has increased from 17 to 18
 - [MessageAdded] Message added: lb_add_del_vip_v3_reply
 - [MessageAdded] Message added: lb_add_del_vip_v3
 lb_types
 - [FileCRC] File CRC changed from 0xba19340c to 0xa59f305c
 - [FileContentsChanged] Number of Enums has increased from 10 to 11
 memclnt
 - [FileVersion] File version changed from 2.1.0 to 2.2.0
 - [FileCRC] File CRC changed from 0xb197c551 to 0xbb41061e
 - [FileContentsChanged] Number of Messages has increased from 28 to 32
 - [MessageAdded] Message added: get_api_msg_list_reply
 - [MessageAdded] Message added: get_api_msg_list
 - [MessageAdded] Message added: get_api_msg_json
 - [MessageAdded] Message added: get_api_msg_json_reply
 npol
 - [FileCRC] File CRC changed from 0x4d281077 to 0x79451d1
 p2p_ethernet
 - [FileMoved] File moved from core/p2p_ethernet.api.json to plugins/p2p_ethernet.api.json
 pipe
 - [FileMoved] File moved from core/pipe.api.json to plugins/pipe.api.json
 pnat
 - [FileContentsChanged] Number of Enums has decreased from 14 to 13
 - [FileContentsChanged] Number of Enumflags has increased from 0 to 1
 sfdp
 - [FileVersion] File version changed from 1.0.0 to 1.1.0
 - [FileCRC] File CRC changed from 0x1c2fb3d9 to 0x83088815
 - [FileContentsChanged] Number of Messages has increased from 20 to 32
 - [FileContentsChanged] Number of Types has increased from 10 to 12
 - [FileContentsChanged] Number of Enums has increased from 9 to 10
 - [MsgOptionAdded] Message sfdp_set_sp_node added option: replaced_by="sfdp_set_sp_node_v2"
 - [MsgOptionAdded] Message sfdp_set_sp_node added option: deprecated
 - [MsgOptionAdded] Message sfdp_set_sp_node_reply added option: replaced_by="sfdp_set_sp_node_v2"
 - [MsgOptionAdded] Message sfdp_set_sp_node_reply added option: deprecated
 - [MessageAdded] Message added: sfdp_set_pre_filter_reply
 - [MessageAdded] Message added: sfdp_get_pre_filter_reply
 - [MessageAdded] Message added: sfdp_set_sp_node_v2
 - [MessageAdded] Message added: sfdp_kill_session_batch
 - [MessageAdded] Message added: sfdp_pre_filter_details
 - [MessageAdded] Message added: sfdp_set_pre_filter
 - [MessageAdded] Message added: sfdp_status_reply
 - [MessageAdded] Message added: sfdp_kill_session_batch_reply
 - [MessageAdded] Message added: sfdp_get_pre_filter
 - [MessageAdded] Message added: sfdp_set_sp_node_v2_reply
 - [MessageAdded] Message added: sfdp_status
 - [MessageAdded] Message added: sfdp_pre_filter_dump
 sfdp_types
 - [FileCRC] File CRC changed from 0x2cd47f8b to 0x7f073ce3
 - [FileContentsChanged] Number of Types has increased from 10 to 11
 - [FileContentsChanged] Number of Enums has increased from 9 to 10
 tcp_check
 - [FileCRC] File CRC changed from 0x327f4d77 to 0x23a387df
 - [FileContentsChanged] Number of Types has increased from 10 to 11
 - [FileContentsChanged] Number of Enums has increased from 9 to 10
 vlib
 - [FileCRC] File CRC changed from 0x9a9e84e4 to 0x54818827
 - [FileContentsChanged] Number of Enums has increased from 0 to 1
```

</details>

<details>
<summary><h2>Detected VPP API issues</h2></summary>

```
 #  │               RULE               │             LOCATION              │                                                                   VIOLATION                                                                   
────┼──────────────────────────────────┼───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 1  │ MESSAGE_DEPRECATE_OLDER_VERSIONS │ plugins/af_xdp.api.json           │ message af_xdp_create_v3_reply has newer version available (af_xdp_create_v4_reply) but is not marked as deprecated                           
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 2  │                                  │ plugins/bpf_trace_filter.api.json │ message bpf_trace_filter_set has newer version available (bpf_trace_filter_set_v2) but is not marked as deprecated                            
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 3  │                                  │                                   │ message bpf_trace_filter_set_reply has newer version available (bpf_trace_filter_set_v2_reply) but is not marked as deprecated                
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 4  │                                  │ plugins/cnat.api.json             │ message cnat_set_snat_addresses has newer version available (cnat_set_snat_addresses_v2) but is not marked as deprecated                      
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 5  │                                  │                                   │ message cnat_set_snat_addresses_reply has newer version available (cnat_set_snat_addresses_v2_reply) but is not marked as deprecated          
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 6  │                                  │ plugins/gre.api.json              │ message gre_tunnel_add_del has newer version available (gre_tunnel_add_del_v2) but is not marked as deprecated                                
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 7  │                                  │                                   │ message gre_tunnel_add_del_reply has newer version available (gre_tunnel_add_del_v2_reply) but is not marked as deprecated                    
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 8  │                                  │ plugins/ikev2.api.json            │ message ikev2_sa_dump has newer version available (ikev2_sa_v2_dump) but is not marked as deprecated                                          
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 9  │                                  │                                   │ message ikev2_sa_details has newer version available (ikev2_sa_v2_details) but is not marked as deprecated                                    
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 10 │                                  │ core/ip.api.json                  │ message ip_table_add_del has newer version available (ip_table_add_del_v2) but is not marked as deprecated                                    
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 11 │                                  │                                   │ message ip_table_add_del_reply has newer version available (ip_table_add_del_v2_reply) but is not marked as deprecated                        
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 12 │                                  │ core/ipsec.api.json               │ message ipsec_sad_entry_add has newer version available (ipsec_sad_entry_add_v2) but is not marked as deprecated                              
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 13 │                                  │                                   │ message ipsec_sad_entry_add_reply has newer version available (ipsec_sad_entry_add_v2_reply) but is not marked as deprecated                  
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 14 │                                  │                                   │ message ipsec_sa_v3_dump has newer version available (ipsec_sa_v4_dump) but is not marked as deprecated                                       
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 15 │                                  │                                   │ message ipsec_sa_v4_dump has newer version available (ipsec_sa_v5_dump) but is not marked as deprecated                                       
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 16 │                                  │                                   │ message ipsec_sa_v3_details has newer version available (ipsec_sa_v4_details) but is not marked as deprecated                                 
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 17 │                                  │                                   │ message ipsec_sa_v4_details has newer version available (ipsec_sa_v5_details) but is not marked as deprecated                                 
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 18 │                                  │ plugins/lb.api.json               │ message lb_add_del_vip has newer version available (lb_add_del_vip_v2) but is not marked as deprecated                                        
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 19 │                                  │                                   │ message lb_add_del_vip_reply has newer version available (lb_add_del_vip_v2_reply) but is not marked as deprecated                            
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 20 │                                  │                                   │ message lb_add_del_vip_v2 has newer version available (lb_add_del_vip_v3) but is not marked as deprecated                                     
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 21 │                                  │                                   │ message lb_add_del_vip_v2_reply has newer version available (lb_add_del_vip_v3_reply) but is not marked as deprecated                         
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 22 │                                  │                                   │ message lb_add_del_as has newer version available (lb_add_del_as_v2) but is not marked as deprecated                                          
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 23 │                                  │                                   │ message lb_add_del_as_reply has newer version available (lb_add_del_as_v2_reply) but is not marked as deprecated                              
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 24 │                                  │                                   │ message lb_as_dump has newer version available (lb_as_v2_dump) but is not marked as deprecated                                                
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 25 │                                  │                                   │ message lb_as_details has newer version available (lb_as_v2_details) but is not marked as deprecated                                          
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 26 │                                  │ plugins/lcp.api.json              │ message lcp_itf_pair_get has newer version available (lcp_itf_pair_get_v2) but is not marked as deprecated                                    
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 27 │                                  │                                   │ message lcp_itf_pair_get_reply has newer version available (lcp_itf_pair_get_v2_reply) but is not marked as deprecated                        
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 28 │                                  │ plugins/pnat.api.json             │ message pnat_binding_add has newer version available (pnat_binding_add_v2) but is not marked as deprecated                                    
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 29 │                                  │                                   │ message pnat_binding_add_reply has newer version available (pnat_binding_add_v2_reply) but is not marked as deprecated                        
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 30 │                                  │ plugins/policer.api.json          │ message policer_bind has newer version available (policer_bind_v2) but is not marked as deprecated                                            
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 31 │                                  │                                   │ message policer_bind_reply has newer version available (policer_bind_v2_reply) but is not marked as deprecated                                
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 32 │                                  │                                   │ message policer_input has newer version available (policer_input_v2) but is not marked as deprecated                                          
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 33 │                                  │                                   │ message policer_input_reply has newer version available (policer_input_v2_reply) but is not marked as deprecated                              
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 34 │                                  │                                   │ message policer_output has newer version available (policer_output_v2) but is not marked as deprecated                                        
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 35 │                                  │                                   │ message policer_output_reply has newer version available (policer_output_v2_reply) but is not marked as deprecated                            
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 36 │                                  │                                   │ message policer_dump has newer version available (policer_dump_v2) but is not marked as deprecated                                            
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 37 │                                  │ plugins/rdma.api.json             │ message rdma_create_v3_reply has newer version available (rdma_create_v4_reply) but is not marked as deprecated                               
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 38 │                                  │                                   │ message rdma_create_v4_reply has newer version available (rdma_create_v5_reply) but is not marked as deprecated                               
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 39 │                                  │ core/sr.api.json                  │ message sr_policies_details has newer version available (sr_policies_v2_details) but is not marked as deprecated                              
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 40 │                                  │ plugins/tracedump.api.json        │ message trace_dump has newer version available (trace_v2_dump) but is not marked as deprecated                                                
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 41 │                                  │                                   │ message trace_details has newer version available (trace_v2_details) but is not marked as deprecated                                          
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 42 │                                  │ plugins/urpf.api.json             │ message urpf_update has newer version available (urpf_update_v2) but is not marked as deprecated                                              
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 43 │                                  │                                   │ message urpf_update_reply has newer version available (urpf_update_v2_reply) but is not marked as deprecated                                  
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 44 │                                  │ plugins/vxlan_gpe.api.json        │ message vxlan_gpe_add_del_tunnel has newer version available (vxlan_gpe_add_del_tunnel_v2) but is not marked as deprecated                    
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 45 │                                  │                                   │ message vxlan_gpe_add_del_tunnel_reply has newer version available (vxlan_gpe_add_del_tunnel_v2_reply) but is not marked as deprecated        
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 46 │                                  │                                   │ message vxlan_gpe_tunnel_dump has newer version available (vxlan_gpe_tunnel_v2_dump) but is not marked as deprecated                          
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 47 │                                  │                                   │ message vxlan_gpe_tunnel_details has newer version available (vxlan_gpe_tunnel_v2_details) but is not marked as deprecated                    
────┼──────────────────────────────────┼───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 48 │ MESSAGE_SAME_STATUS              │ plugins/af_xdp.api.json           │ message af_xdp_create_v3 does not have consistent status (deprecated) with related message: af_xdp_create_v3_reply (n/a)                      
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 49 │                                  │ core/bond.api.json                │ message bond_create does not have consistent status (deprecated) with related message: bond_create_reply (n/a)                                
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 50 │                                  │                                   │ message bond_enslave does not have consistent status (deprecated) with related message: bond_enslave_reply (n/a)                              
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 51 │                                  │                                   │ message sw_interface_bond_dump does not have consistent status (deprecated) with related message: sw_interface_bond_details (n/a)             
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 52 │                                  │                                   │ message sw_interface_slave_dump does not have consistent status (deprecated) with related message: sw_interface_slave_details (n/a)           
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 53 │                                  │ plugins/det44.api.json            │ message det44_get_timeouts does not have consistent status (n/a) with related message: det44_get_timeouts_reply (in_progress)                 
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 54 │                                  │ plugins/geneve.api.json           │ message geneve_add_del_tunnel does not have consistent status (deprecated) with related message: geneve_add_del_tunnel_reply (n/a)            
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 55 │                                  │ core/l2.api.json                  │ message want_l2_macs_events does not have consistent status (deprecated) with related message: l2_macs_event (n/a)                            
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 56 │                                  │ plugins/lcp.api.json              │ message lcp_default_ns_get does not have consistent status (n/a) with related message: lcp_default_ns_get_reply (in_progress)                 
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 57 │                                  │                                   │ message lcp_itf_pair_get does not have consistent status (n/a) with related message: lcp_itf_pair_details (in_progress)                       
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 58 │                                  │                                   │ message lcp_itf_pair_get_v2 does not have consistent status (n/a) with related message: lcp_itf_pair_details (in_progress)                    
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 59 │                                  │ plugins/lldp.api.json             │ message lldp_dump does not have consistent status (n/a) with related message: lldp_details (in_progress)                                      
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 60 │                                  │ plugins/map.api.json              │ message map_domain_dump does not have consistent status (deprecated) with related message: map_domain_details (n/a)                           
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 61 │                                  │ plugins/rdma.api.json             │ message rdma_create_v3 does not have consistent status (deprecated) with related message: rdma_create_v3_reply (n/a)                          
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 62 │                                  │                                   │ message rdma_create_v4 does not have consistent status (deprecated) with related message: rdma_create_v4_reply (n/a)                          
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 63 │                                  │ core/session.api.json             │ message app_namespace_add_del_v4 does not have consistent status (deprecated) with related message: app_namespace_add_del_v4_reply (n/a)      
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 64 │                                  │ plugins/sflow.api.json            │ message sflow_sampling_rate_get does not have consistent status (n/a) with related message: sflow_sampling_rate_get_reply (in_progress)       
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 65 │                                  │                                   │ message sflow_polling_interval_get does not have consistent status (n/a) with related message: sflow_polling_interval_get_reply (in_progress) 
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 66 │                                  │                                   │ message sflow_header_bytes_get does not have consistent status (n/a) with related message: sflow_header_bytes_get_reply (in_progress)         
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 67 │                                  │                                   │ message sflow_direction_get does not have consistent status (n/a) with related message: sflow_direction_get_reply (in_progress)               
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 68 │                                  │                                   │ message sflow_drop_monitoring_get does not have consistent status (n/a) with related message: sflow_drop_monitoring_get_reply (in_progress)   
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 69 │                                  │ core/sr.api.json                  │ message sr_policies_dump does not have consistent status (deprecated) with related message: sr_policies_details (n/a)                         
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 70 │                                  │ plugins/vmxnet3.api.json          │ message vmxnet3_dump does not have consistent status (deprecated) with related message: vmxnet3_details (n/a)                                 
────┼──────────────────────────────────┼───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 71 │ UNUSED_MESSAGE                   │ plugins/gre.api.json              │ message gre_tunnel_dump_reply is not used by services                                                                                         
────┤                                  │                                   ├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 72 │                                  │                                   │ message gre_tunnel_v2_dump_reply is not used by services                                                                                      
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 73 │                                  │ plugins/mactime.api.json          │ message mactime_dump_reply is not used by services                                                                                            
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 74 │                                  │ core/qos.api.json                 │ message qos_mark_details_reply is not used by services                                                                                        
────┤                                  ├───────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 75 │                                  │ plugins/snort.api.json            │ message snort_instance_v2_details_reply is not used by services                                                                               
```

</details>

