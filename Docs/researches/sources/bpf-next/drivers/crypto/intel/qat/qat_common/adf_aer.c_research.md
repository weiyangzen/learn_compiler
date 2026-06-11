# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_aer.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_aer.c`
PCI AER/reset orchestration and fatal-error recovery. It implements `adf_err_handler`, async/sync reset scheduling via workqueues, FLR and secondary-bus reset helpers, device restore/restart sequences, SR-IOV re-enable notifications, and a separate fatal-error worker path for firmware/hardware-reported fatal errors. Dependencies include devmgr lookup, `adf_dev_up/down/restart`, PFVF notifications, arbitration exit, and misc workqueue helpers. Integration role: this is the main reliability path after PCI/AER or internal fatal faults. Risks: many paths assume valid `accel_dev`; restart completion waits are fixed at 10s; `adf_error_detected()` clears bus mastering before teardown, which is correct but easy to overlook when debugging DMA failures.
