# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.h

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.h`
- Purpose: central shared header for the BPF offload subsystem, defining driver-private state, per-insn metadata, relocation tags, convenience register aliases, and exported function prototypes.
- Important symbols/config:
  - Relocation scratch field `OP_RELO_TYPE` and `enum nfp_relo_type` define the internal relocation protocol used by the JIT before final per-vNIC fixup.
  - Static register aliases (`stack_reg`, `plen_reg`, `pptr_reg`, `imm_a/b`, `ret_reg`) encode the JIT’s calling/register convention.
  - `struct nfp_app_bpf` stores app-wide capability state, helper addresses, control-message sizing, map accounting, and feature flags.
  - `struct nfp_bpf_map` adds per-offloaded-map cache state and word-level usage tracking.
  - `struct nfp_insn_meta` is the core enriched BPF instruction record used across verification, optimization, and translation.
  - `struct nfp_prog` is the compilation unit: raw/generated code, stack/relocation targets, map records, subprogram metadata, and the instruction list.
- Dependencies: kernel BPF verifier types, rhashtable, skbuff, NFP CCM, NFP assembler helpers, and wire ABI from `fw.h`.
- Integration role: this is the shared schema linking `verifier.c`, `jit.c`, `offload.c`, `cmsg.c`, and `main.c`.
- Risks:
  - `struct nfp_insn_meta` is overloaded through unions; each pipeline stage must interpret the active fields correctly.
  - Many helpers/macros assume the JIT’s fixed register assignment scheme; mismatches would be catastrophic.
- Study notes: this header is the map of the subsystem. Read it before `jit.c` or `verifier.c` to understand the custom metadata carried between phases.
