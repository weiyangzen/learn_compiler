# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.c`
Purpose: handles Gen4 power-management interrupts, firmware host messaging, and PM enablement. Important symbols: `send_host_msg()`, workqueue bottom half `pm_bh_handler()`, `adf_gen4_handle_pm_interrupt()`, and `adf_gen4_enable_pm()`. Dependencies: PM register definitions, config lookup (`ADF_PM_IDLE_SUPPORT`), admin PM init, misc workqueue submission, and `struct adf_pm` counters on `accel_dev`. Integration role: translates PM interrupt status into firmware host responses and debug/accounting updates while masking/unmasking the PM interrupt source safely. Risks/study notes: host-message behavior depends on string config parsing; IRQ top half allocates with `GFP_ATOMIC` and defers work, so low-memory paths can drop PM handling.
