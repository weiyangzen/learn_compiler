# Research: sources/bpf-next/arch/powerpc/kvm/book3s_paired_singles.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_paired_singles.c`
- Purpose: software emulation for paired-single/Gekko-era floating-point behavior, plus related scalar FPR load/store cases used when native execution is unavailable or intentionally trapped.
- Important symbols/config: instruction opcode tables, `kvmppc_inst_is_paired_single()`, load/store helpers for FPR and PSQ forms, generic PS arithmetic helpers (`kvmppc_ps_one_in/two_in/three_in`), and the dispatcher `kvmppc_emulate_paired_single()`. Controlled by guest `BOOK3S_HFLAG_PAIRED_SINGLE`.
- Dependencies/integration: depends on memory/MMIO helpers (`kvmppc_ld/st`, `kvmppc_handle_load/store`), floating-point conversion helpers (`kvm_cvt_fd/df`), and many software FP ops (`fps_*`, `fpd_*`). It manipulates both `FPR` and `qpr[]` shadow state.
- Risks: some instruction classes are explicitly unimplemented (`CMP*`, pieces of FPSCR control), `RC` handling is mostly `WARN_ON`, and PSQ quantization selector `i` is parsed but not used in the load/store helpers shown here.
- Study notes: distinguish between “paired-single register model” (`FPR` high lane + `qpr` low lane) and true scalar FP ops reused here. Memory faults are converted into guest DSI injection rather than host faults.
