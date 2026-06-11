# Research: sources/bpf-next/arch/powerpc/include/asm/plpar_wrappers.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/plpar_wrappers.h`
Purpose: thin inline wrapper layer over pSeries PAPR hypervisor calls (`plpar_hcall*`) for MMU, VPA, TCE, guest, HTM, and partition-mode operations.

Important symbols/configuration: gated by `CONFIG_PPC_PSERIES`; key helpers include `plpar_pte_*`, `plpar_tce_*`, `plpar_set_mode()`, guest lifecycle helpers (`plpar_guest_create*`, `*_get_state`, `*_run_vcpu`, `*_delete`), and `pseries_rpt_invalidate()`. Non-pSeries builds get stubbed zero-return helpers for a subset of APIs.

Dependencies: relies on `<asm/hvcall.h>` constants like `H_*`, return-buffer sizes `PLPAR_HCALL_BUFSIZE`/`PLPAR_HCALL9_BUFSIZE`, and scheduler/delay helpers (`cond_resched`, `cpu_relax`, `msleep`, `mdelay`).

Integration role: centralizes retry policy for `H_BUSY`/`H_IS_LONG_BUSY` and extracts return values from hypervisor return buffers so callers can use typed C helpers rather than raw hcalls.

Risks: retry behavior differs by call site (`cond_resched`, spin with `cpu_relax`, `mdelay`, or `msleep`), so latency/context assumptions matter; several helpers write output parameters unconditionally after hcall return; `pseries_rpt_invalidate()` escalates to full flush then `BUG()` on persistent failure.

Study notes: watch the distinction between normal and `_raw` variants for real-mode use; `cede_processor()` deliberately uses a non-traced hcall in RCU idle context; guest-state APIs surface failing element index only for specific hypervisor validation errors.
