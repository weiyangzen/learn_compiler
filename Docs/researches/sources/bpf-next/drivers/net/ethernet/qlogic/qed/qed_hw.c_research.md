# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.c

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hw.c`
- Purpose: low-level hardware access layer for QED PF/VF functions. It manages PTT window allocation/programming, register read/write helpers, bulk BAR copies, PXP pretend operations, DMAE command construction/execution, and generic HW error notification.
- Important symbols: `struct qed_ptt`, `struct qed_ptt_pool`, `qed_ptt_pool_alloc/free`, `qed_ptt_acquire_context`, `qed_ptt_set_win`, `qed_wr`, `qed_rd`, `qed_memcpy_{from,to}`, pretend helpers (`qed_fid_pretend`, `qed_port_pretend`, `qed_port_fid_pretend`), DMAE helpers (`qed_dmae_opcode`, `qed_dmae_execute_command`, `qed_dmae_host2grc`, `qed_dmae_grc2host`, `qed_dmae_host2host`), `qed_hw_err_notify`, `qed_dmae_sanity`.
- Configuration/constants: timeout policy for PTT acquisition differs for atomic vs sleepable paths; PTT window addresses derive from `PXP_*` register layout; DMAE completion waits poll `DMAE_COMPLETION_VAL` with `DMAE_MIN_WAIT_TIME`; channel is tied to `rel_pf_id`.
- Dependencies: heavy use of register macros and hardware layouts from `qed_hsi.h`, `qed_reg_addr.h`, `qed.h`; coherent DMA APIs for DMAE command/completion/intermediate buffers; callers need a valid `qed_hwfn`, often a reserved or acquired `qed_ptt`.
- Integration role: this is the core substrate used by init, interrupt, tunnel, queue-manager, and protocol code. Higher layers mostly program hardware by going through `qed_wr`/`qed_rd`/DMAE rather than touching BAR mappings directly.
- Risks: `qed_memcpy_hw()` assumes dword-granular transfers and silently truncates any non-4-byte tail; PTT acquisition spins/sleeps until timeout, so leaks or unreleased PTTs can stall unrelated flows; DMAE wait uses polling and can report success during recovery by design; several paths write packed structs directly via casts/endian conversions, so layout drift would be dangerous.
- Study notes: trace the flow `qed_wr/qed_rd -> qed_set_ptt -> qed_ptt_set_win`; then study DMAE as `opcode setup -> command buffer write -> GO register -> completion polling`. Pretend support is PXP-specific context switching for register access, not a generic software indirection.
