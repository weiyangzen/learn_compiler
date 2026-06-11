# Research: sources/bpf-next/drivers/crypto/hisilicon/qm.c

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/qm.c`
- Purpose: core HiSilicon QM (queue manager) driver for accelerator devices. It owns PCI/MMIO setup, queue-pair lifecycle, doorbells/mailboxes, EQ/AEQ/abnormal IRQs, UACCE exposure, SR-IOV VF queue partitioning, runtime PM, and PF/VF reset/error orchestration.
- Important symbols/configuration: large register map and bitfield macros define hardware ABI; `struct hisi_qm_hw_ops` abstracts HW version differences (`qm_hw_ops_v1`..`v4`); capability tables (`qm_cap_query_info`, `qm_cap_info_*`, `qm_basic_info`) drive version/cap probing; mailbox structs (`qm_mailbox`) and queue context structs (`qm_sqc/cqc/eqc/aeqc` via `qm_common.h`) are written directly to hardware.
- Main flow: `hisi_qm_init()` does PCI/resource/IRQ/memory/workqueue/UACCE setup; `hisi_qm_start()` programs VFT/EQ/AEQ/SQC/CQC and enables interrupts; `hisi_qm_create_qp()` / `hisi_qm_start_qp()` allocate and arm queue pairs; `hisi_qp_send()` writes SQEs and rings doorbells; IRQ handlers (`qm_eq_irq`, `qm_aeq_thread`, `qm_abnormal_irq`, `qm_mb_cmd_irq`) drive completions, fault handling, and PF/VF command traffic.
- Dependencies/integration: tightly coupled to `linux/hisi_acc_qm.h`, UACCE, PCI SR-IOV, runtime PM, ACPI reset methods, and per-accelerator error hooks in `qm->err_ini`. Higher-level accelerator drivers reuse exported helpers such as `hisi_qm_init/start/stop/uninit`, `hisi_qm_alloc_qps_node`, `hisi_qm_mb`, and reset/AER hooks.
- Risks: heavy concurrency across IRQs, workqueues, PM, resets, and PF/VF messaging; many state transitions depend on bits in `misc_ctl`/`status.flags`; mailbox implementation is ARM64-specific inline asm and returns zeroed data on other arches; queue invalidation/reset paths are subtle and can strand in-flight work; QoS/debugfs/reset share `QM_RESETTING`; hardware-version conditionals materially change behavior.
- Study notes: read this by lifecycle and plane: initialization/caps, queue programming, interrupt/completion path, PF/VF messaging, then reset/error recovery. The most ABI-sensitive pieces are the mailbox/doorbell formats, queue context packing, and VFT/shaper programming.
