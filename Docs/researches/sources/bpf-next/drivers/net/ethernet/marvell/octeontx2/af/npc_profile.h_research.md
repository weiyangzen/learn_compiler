# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/npc_profile.h

Source group: `group-002535-0617df2c9c66`
Grouped report: `Docs/researches/groups/group-002535-0617df2c9c66_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/npc_profile.h`
This header is a data-heavy hardware profile definition for the OcteonTX2/CN20K NPC parser pipeline. It encodes protocol constants, parser-state enums, layer/error flags, KPU CAM match tables, KPU action tables, default layer-type defaults, and a default MCAM key-extraction profile. The file is effectively declarative firmware/configuration source for packet classification rather than algorithmic C logic.

Important symbols/configuration:
- `NPC_KPU_PROFILE_VER`, `NPC_KPU_VER_*` expose profile versioning; the version is consumed as a packed major/minor/patch value.
- Protocol/format constants cover EtherTypes, PPP protocol IDs, IP next-header values, UDP/TCP well-known ports, GRE/VXLAN/GENEVE/GTP/NSH/MPLS bitfields, and TCP/IP header masks.
- `enum npc_kpu_parser_state` defines the parser state machine across `KPU1`..`KPU16`, including outer L2/L3/L4 parsing and multiple tunnel/inner-packet states.
- Layer/user flags (`npc_kpu_la_*`, `lb_*`, `lc_*`, `ld_*`, `le_*`, `lf_*`, `lg_*`, `lh_*`) annotate parse results such as “has VLAN”, “IP fragment”, “GRE has key”, or “TCP has options”.
- `enum npc_kpu_err_code` and `enum NPC_ERRLEV_E` define parser-visible error taxonomy and reporting level.
- `NPC_KPU_NOP_CAM` / `NPC_KPU_NOP_ACTION` provide zero-op table fillers; the many `kpuN_cam_entries[]` and `kpuN_action_entries[]` arrays are the actual hardware profile tables.
- `npc_kpu_profiles[]` aggregates all 16 KPU tables in manifest order for downstream programming.
- `npc_lt_defaults` establishes default LID/LTYPE matches for common fields such as outer/inner IP, TCP/UDP/SCTP, IPsec, VLAN, and ethertype lookup.
- `npc_mkex_default` defines the default MCAM key extraction layout for RX/TX, using `KEX_LD_CFG(...)` to pack extraction descriptors.

Dependencies visible in this file:
- It depends on many types/macros defined elsewhere: `struct npc_kpu_profile_action`, `struct npc_kpu_profile_cam`, `struct npc_kpu_profile`, `struct npc_lt_def_cfg`, `struct npc_mcam_kex`, `NPC_LID_*`, `NPC_LT_*`, `NIX_INTF_RX/TX`, `NPC_PARSE_NIBBLE_*`, `NPC_MCAM_KEY_X2`, `NPC_EXACT_NIBBLE_HIT`, `ARRAY_SIZE`, `__maybe_unused`, and kernel integer types like `u16`/`u64`.
- The table layout strongly depends on consumers interpreting entry order, offsets, and flag bits exactly; this is ABI-like data for the NIC parser.

Integration role:
- `kpu*_cam_entries` define match predicates for each parser stage.
- `kpu*_action_entries` define the next parser state, offsets, layer typing, flags, and error behavior for each CAM hit.
- `npc_kpu_profiles[]`, `npc_lt_defaults`, and `npc_mkex_default` look like the exported defaults a driver programs into NPC/MCAM hardware during initialization.
- `ikpu_action_entries[]` appears to be a separate initial action profile for early/ingress KPU setup before the numbered profile tables.

Risks and maintenance concerns:
- Ordering is semantically significant: CAM and action arrays must stay aligned entry-for-entry.
- The file is repetitive and sparse; copy/paste mistakes are easy and hard to detect by review alone.
- Many terminal/error entries use nearly identical zeroed records, so a wrong state/LID/LTYPE/offset can silently misclassify traffic.
- Version packing/extraction assumes the constant width and bit layout remain stable.
- Hardware-facing constants make refactors risky: renumbering enums or reordering array elements can break parser programming without compiler help.

Study notes:
- Read it as a declarative parser graph: `kpu1` starts at outer L2, `kpu5` handles IP/IP6/MPLS, `kpu8` handles L4/GRE, `kpu9`..`kpu11` handle tunnels/inner L2, `kpu12`..`kpu15` handle inner L3/L4, and `kpu16` terminates in payload/data states.
- `LID`/`LTYPE` pairs are the main classification outputs; user/layer flags add nuance for later matching.
- `npc_mkex_default` is the compact summary of which bytes the MCAM can later match on; it is the best place to study field extraction semantics after understanding the parser tables.
