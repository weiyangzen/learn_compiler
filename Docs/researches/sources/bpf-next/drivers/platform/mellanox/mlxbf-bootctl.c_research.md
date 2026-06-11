# Research: sources/bpf-next/drivers/platform/mellanox/mlxbf-bootctl.c

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mellanox/mlxbf-bootctl.c`
- Purpose: BlueField/Mellanox platform driver exposing firmware boot/reset/manufacturing controls through sysfs plus a binary `bootfifo` log stream. It bridges Linux to ATF/SiP services via SMCCC and to RShim FIFO/log MMIO registers.
- Important symbols:
  - `mlxbf_bootctl_smc()` is the core ATF call wrapper used by most sysfs handlers.
  - `boot_names[]`, `mlxbf_bootctl_reset_action_to_val()`, `mlxbf_bootctl_action_to_string()` translate textual boot actions for `reset_action` and `second_reset_action`.
  - Lifecycle / secure boot reporting is implemented in `lifecycle_state_show()` and `secure_boot_fuse_state_show()`.
  - Manufacturing EEPROM access is split across typed sysfs handlers: `oob_mac`, `opn`, `sku`, `modl`, `sn`, `uuid`, `rev`, plus `mfg_lock`.
  - RShim logging path uses `mlxbf_rsh_log_sem_lock()`, `rsh_log_store()`, and MMIO scratch buffer registers; boot FIFO read path is `mlxbf_bootctl_bootfifo_read()`.
- Dependencies/configuration:
  - ACPI match: `MLNXBF04`.
  - Depends on ARM SMCCC, sysfs, ACPI, platform MMIO resources, and constants from `mlxbf-bootctl.h`.
  - Uses 4 MMIO resources in probe: bootfifo data/count, semaphore, scratch buffer region.
- Integration role:
  - Publishes many device attributes through `mlxbf_bootctl_groups` and one binary sysfs file `bootfifo`.
  - Probe validates ATF service UUID, maps MMIO, and proactively resets boot mode to `MLXBF_BOOTCTL_EMMC` to undo watchdog-triggered swap state.
- Risks:
  - Several MMIO pointers and driver state are file-global, so the implementation is effectively single-instance.
  - Some store handlers (`os_up_store()`, `mfg_lock_store()`) do not check `res.a0`; they report success even if firmware rejected the operation.
  - Raw string manufacturing writes use fixed-size `u64` arrays and `memcpy`; newline handling is caller-dependent.
  - `rsh_log_store()` silently truncates when scratch space is exhausted.
- Study notes:
  - Good file to study for Linux sysfs-to-firmware bridging patterns and mixed SMC/MMIO control planes.
  - The manufacturing object layout is encoded by enum ordering rather than a schema object, so header/file consistency matters.
