# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/jit.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/jit.c`
- Purpose: the eBPF-to-NFP microcode JIT. It emits NFP instructions, performs several driver-side optimizations, fixes relocations/branches, and prepares per-vNIC relocated images with ECC.
- Important symbols/flow:
  - Low-level emitters/wrappers: `emit_cmd`, `emit_br`, `emit_immed`, `emit_shf`, `emit_alu`, `emit_mul`, `emit_ld_field`, plus wrappers like `wrp_immed`, `wrp_mov`, `wrp_zext`.
  - Translation callbacks: `instr_cb[256]` maps BPF opcodes to translator handlers (`mov_*`, `mem_ldx*`, `cmp_*`, `call`, `jmp_exit`, etc.).
  - Helper handling: `adjust_head()`, `adjust_tail()`, `map_call_stack_common()`, `nfp_perf_event_output()`, `nfp_queue_select()`.
  - Program assembly: `nfp_translate()` emits intro, per-insn code, outro, prefetch NOPs, then `nfp_fixup_branches()`.
  - Optimizations: register-init elision, negative add/sub normalization, load-mask/load-shift removal, memcpy gather (`nfp_bpf_opt_ldst_gather()`), and packet-read caching (`nfp_bpf_opt_pkt_cache()`).
  - Final relocation: `nfp_bpf_relo_for_vnic()` resolves special branch/immediate relocations and computes instruction ECC via `nfp_bpf_ustore_calc()`.
- Dependencies: heavy use of `main.h` metadata (`nfp_insn_meta`, verifier-derived bounds/types), NFP assembler helpers/macros from `nfp_asm.h`, `nfp_net_ctrl.h`, helper capability addresses in `nfp_app_bpf`, and BPF core opcodes/types.
- Integration role: this is the core compiler backend. `offload.c` prepares an `nfp_prog`, `verifier.c` annotates it, this file optimizes/translates it, and `offload.c` later DMA-loads the relocated image.
- Risks:
  - Correctness depends on verifier metadata and many hand-maintained invariants: stack alignment, shift ranges, branch-delay slot accounting, pseudo-call fixups, and map pointer replacement.
  - Some optimizations are intentionally conservative but still intricate, especially memcpy gathering and packet-cache reuse across control flow.
  - Error handling often records `nfp_prog->error` deep inside emitters; callers must stop promptly, which this file generally does.
- Study notes: read in layers: emitters/wrappers first, then `instr_cb`, then `nfp_translate()`, then the optimization passes. The file is a backend compiler plus lightweight optimizer, not just a serializer.
