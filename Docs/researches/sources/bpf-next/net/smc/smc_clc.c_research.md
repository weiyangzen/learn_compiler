# Research: sources/bpf-next/net/smc/smc_clc.c

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_clc.c`
- Purpose: implements the CLC handshake over the internal TCP socket, including proposal/accept/confirm/decline messaging, EID management, prefix matching, and v2 feature negotiation.
- Important symbols/configuration:
  - EID table management: `smc_clc_eid_table`, `smc_clc_ueid_add/remove/count`, netlink handlers for UEID/SEID.
  - EID matching: `smc_clc_match_eid()`.
  - Message validation/parsing: `smc_clc_msg_hdr_valid()`, `smc_clc_msg_prop_valid()`, `smc_clc_msg_acc_conf_valid()`, `smc_clc_msg_decl_valid()`.
  - Prefix handling: `smc_clc_prfx_set()`, `smc_clc_prfx_match()`, IPv4/IPv6 helpers.
  - TCP receive/send paths: `smc_clc_wait_msg()`, `smc_clc_send_decline()`, `smc_clc_send_proposal()`, `smc_clc_send_accept()`, `smc_clc_send_confirm()`.
  - v2 negotiation: `smc_clc_srv_v2x_features_validate()`, `smc_clc_clnt_v2x_features_validate()`, `smc_clc_v2x_features_confirm_check()`.
- Dependencies:
  - Uses socket/TCP APIs, device/address metadata, utsname, netlink family definitions, and SMC IB/ISM helpers.
  - Heavily coupled to layout definitions from `smc_clc.h` and negotiation inputs in `smc_init_info`.
- Integration role:
  - This is the control-plane serializer/parser used by `af_smc.c` during connect and listen setup.
  - It is also the owner of local hostname/EID policy that influences v2 endpoint matching.
- Risks:
  - Message length/offset validation is subtle; proposal parsing uses multiple embedded variable-length regions.
  - `smc_clc_wait_msg()` peeks headers, then drains exact lengths from the TCP stream; any mismatch can desynchronize the byte stream.
  - UEID/SEID semantics are configuration-sensitive and partially architecture-specific (`CONFIG_S390`).
- Study notes:
  - Read this file together with `smc_clc.h`; most complexity comes from variable-length v2 message composition and parsing.
  - The code distinguishes transport selection from transport setup: CLC only negotiates and exchanges metadata.
