# Research: sources/bpf-next/net/smc/smc_clc.h

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_clc.h`
- Purpose: defines CLC protocol constants, decline reason codes, wire layouts for proposal/accept/confirm/decline messages, and parsing helpers for variable-length v2 areas.
- Important symbols/configuration:
  - Message types: `SMC_CLC_PROPOSAL`, `SMC_CLC_ACCEPT`, `SMC_CLC_CONFIRM`, `SMC_CLC_DECLINE`.
  - Transport/type encoding: `SMC_TYPE_R`, `SMC_TYPE_D`, `SMC_TYPE_N`, `SMC_TYPE_B`, `SMC_FIRST_CONTACT_MASK`.
  - Decline reason namespace: `SMC_CLC_DECL_*`.
  - Wire structs: `smc_clc_msg_hdr`, `smc_clc_msg_proposal`, `smc_clc_v2_extension`, `smc_clc_smcd_v2_extension`, `smc_clc_msg_accept_confirm`, `smc_clc_msg_decline`, `smc_clc_msg_decline_v2`.
  - Variable-area helpers: `smc_clc_proposal_get_prefix()`, `smc_get_clc_msg_smcd()`, `smc_get_clc_v2_ext()`, `smc_get_clc_smcd_v2_ext()`, `smc_get_clc_first_contact_ext()`.
- Dependencies:
  - Includes `linux/smc.h`, RDMA verbs, `smc.h`, `smc_netlink.h`.
  - Serves as the protocol contract for `smc_clc.c` and handshake logic in `af_smc.c`.
- Integration role:
  - Encodes the on-the-wire handshake ABI and the symbolic error space used throughout connect/listen fallback logic.
- Risks:
  - Flexible-array and offset-based parsing require exact size discipline.
  - Many structs are packed or fixed by RFC/IBM format comments; accidental field movement would be protocol-breaking.
- Study notes:
  - This header is the protocol reference for handshake analysis.
  - The helper accessors are important because the v2 payload is not at fixed offsets once optional sections are present.
