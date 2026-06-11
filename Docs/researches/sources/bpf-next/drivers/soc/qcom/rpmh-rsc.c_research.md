# Research: sources/bpf-next/drivers/soc/qcom/rpmh-rsc.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rpmh-rsc.c`
- Purpose: low-level RPMh RSC controller driver that manages TCS hardware, IRQ completion, PM/genpd integration, and programming of active/sleep/wake/control requests.
- Important symbols/configuration: version-dependent register offset tables (`rpmh_rsc_reg_offset_ver_2_7`, `_ver_3_0`), helpers for TCS register addressing, `tcs_in_use` tracking, and key exported internals `rpmh_rsc_send_data`, `rpmh_rsc_write_ctrl_data`, `rpmh_rsc_invalidate`, `rpmh_rsc_write_next_wakeup`.
- Dependencies: cmd-db, TCS public types, CPU PM or genpd notifiers, IRQs, OF `qcom,tcs-offset` and `qcom,tcs-config`, and tracepoints from `trace-rpmh.h`.
- Integration role: hardware-facing half of RPMh; `rpmh.c` uses it to send active requests immediately and flush cached sleep/wake votes into controller TCSes.
- Risks: concurrency is subtle. Active transfers require interrupts enabled and careful `drv->lock` discipline; wake TCS borrowing for active transfers adds extra invalidation/IRQ-state complexity. Misparsed TCS config corrupts all later programming.
- Study notes: the file’s large hardware overview comment is essential context. Control flow splits cleanly: active-only uses AMC trigger/IRQ completion; sleep/wake merely populate controller memory for firmware/solver consumption.
