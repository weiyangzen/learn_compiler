# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/verifier.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/verifier.c`
- Purpose: NFP-specific verifier hook layer. It validates helper availability and pointer usage, records per-instruction metadata needed by the JIT, tracks map-value usage modes, and finalizes stack/subprogram information.
- Important symbols/flow:
  - `nfp_bpf_goto_meta()` is the metadata indexer used throughout the pipeline.
  - Helper validation: `nfp_bpf_check_helper_call()` enforces firmware feature availability and argument constraints for adjust-head/tail, map helpers, `get_prandom_u32`, and `perf_event_output`.
  - Pointer/memory validation: `nfp_bpf_check_ptr()`, `nfp_bpf_check_store()`, `nfp_bpf_check_atomic()`, `nfp_bpf_check_stack_access()`.
  - Map usage tracking: `nfp_bpf_map_mark_used*()` and `nfp_bpf_map_update_value_ok()` feed the endian/atomic constraints consumed later in `offload.c`.
  - ALU restrictions: `nfp_bpf_check_alu()` limits mul/div to ranges the JIT/hardware backend can implement.
  - Finalization: `nfp_bpf_finalize()` assigns subprogram indices, computes total stack usage across pseudo-calls, checks firmware stack limit, and records verifier `zext_dst` info into metadata flags.
- Dependencies: kernel verifier state (`bpf_verifier_env`, `bpf_reg_state`, subprog info), BPF capability state from `struct nfp_app_bpf`, and map private state from `main.h`.
- Integration role: this file is the bridge from generic kernel verification to NFP-specific codegen assumptions; it populates the metadata that makes `jit.c` possible.
- Risks:
  - Many rejections are backend-driven rather than semantic-BPF-driven; unsupported but valid eBPF is expected.
  - Stack and pointer-path consistency checks are strict because the JIT assumes stable alignment/offset properties.
  - `perf_event_output` semantics differ on offload, and the code warns about that explicitly.
- Study notes: if a valid BPF program fails offload, this file is usually the first place to inspect; it encodes the hardware/compiler contract.
