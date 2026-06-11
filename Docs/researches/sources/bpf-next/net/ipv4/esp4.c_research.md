# Research: sources/bpf-next/net/ipv4/esp4.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/esp4.c`
Purpose: software IPv4 ESP transform implementation for XFRM/IPsec. It builds outbound ESP packets, performs AEAD/authenc encryption and decryption, handles ESN header shuffling, and integrates UDP/TCP encapsulation plus ICMP error handling.

Important symbols/configuration: `struct esp_skb_cb` stores temporary crypto state in `skb->cb`; `esp_alloc_tmp()` and helpers lay out IV/request/SG scratch memory; `esp_output_head()` appends trailer/padding and manages in-place vs copied skb layout; `esp_output_tail()` submits AEAD encryption; `esp_input()` submits AEAD decryption; `esp_remove_trailer()` validates pad length and returns next header; ESN flows use `esp_output_set_extra()`, `esp_output_restore_header()`, `esp_input_set_header()`, and paired completion callbacks. `CONFIG_INET_ESPINTCP` enables TCP encapsulation paths.

Dependencies: crypto AEAD/authenc APIs, XFRM state/offload metadata, skb scatter-gather helpers, ESP trailer helpers from `net/esp.h`, TCP/UDP encapsulation helpers, PMTU/redirect handling, and input/output resume hooks in the XFRM stack.

Integration role: registered as `xfrm_type` for `IPPROTO_ESP` in `esp4_init()`. Outbound packets enter via `esp_output()`, inbound via `esp_input()`, and upper XFRM layers resume processing through `xfrm_output_resume()` / `xfrm_input_resume()`. It is the software fallback and baseline behavior that offload code mirrors.

Risks: scratch-buffer ownership and SG page refs are easy to leak or double-release; ESN modifies header layout transiently and must be restored on all completion paths; transport encapsulation changes checksum/protocol expectations; `esp_remove_trailer()` trusts decrypted padding structure and treats dummy packets specially (`IPPROTO_NONE`). MTU checks differ between plain ESP, UDP, and TCP encap.

Study notes: follow outbound in order `esp_output()` -> `esp_output_head()` -> `esp_output_tail()` -> completion callback, then inbound `esp_input()` -> completion -> `esp_input_done2()`. The ESN logic is easier to understand if you track the temporary 4-byte header shift explicitly.
