# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser_rt.c

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser_rt.c`
- Purpose: software execution engine for the parsed ICE parser program, including GPR/flag state management, boost/parse-graph matching, limited ALU execution, marker/protocol accumulation, and result synthesis.
- Important symbols: lifecycle `ice_parser_rt_reset`, `ice_parser_rt_pktbuf_set`, `ice_parser_rt_execute`; key builders `ice_bst_key_init`, `ice_pk_build`; execution helpers `ice_alu_exe`, `ice_alu_pg_exe`, `ice_proto_off_update`, `ice_marker_update`, `ice_result_resolve`.
- Dependencies/configuration: depends on parser tables built in `ice_parser.c`, constants/structs from `ice_parser.h`, and debug helpers from `ice_osdep.h`.
- Integration role: called by `ice_parser_run` to emulate hardware parsing over a packet buffer and produce a `struct ice_parser_result`, including derived key-builder flags.
- Risks: ALU support is partial in the visible code (`MOV_ADD`, `ADD`, `ORLT`, `OREQ`, `SETEQ`, `MOV_XOR`, etc. only), so unsupported opcodes degrade to debug-only no-ops; `ice_err_add` appears to update `pu->flg_val` instead of `pu->err_val`, which looks like a likely bug in pending error propagation; `ice_reg_bit_sel` ignores its `reg_idx` parameter and always indexes from `ICE_GPR_HV_IDX`, also suspicious for non-HV register extraction; result synthesis fills `flags_sw`, `flags_fd`, and `flags_rss` but not `flags_acl`.
- Study notes: execution order is governed by `pg_prio`; boost hits can selectively override iMEM ALUs and/or PG key generation; parser stops on last-round, HO beyond packet length, or parse-graph miss, but still resolves a partial result.
