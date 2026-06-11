# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.c`
- Purpose: implements ath12k’s MHI controller lifecycle for PCI devices: register/unregister, power transitions, suspend/resume, crash/RDDM handling, and low-level vector/register reset helpers.
- Important symbols/config: `MHI_TIMEOUT_DEFAULT_MS`, OTP board-ID selection for dual-MAC firmware, callback translation helpers, `ath12k_mhi_register()`, `ath12k_mhi_start()/stop()`, and the internal state machine driven by `enum ath12k_mhi_state` plus bitfield helpers `ath12k_mhi_set_state_bit()` / `ath12k_mhi_check_state_bit()`.
- Dependencies/integration/risk notes: depends on PCI register accessors from `pci.c`, MHI core APIs (`mhi_register_controller`, `mhi_sync_power_up`, `mhi_force_rddm_mode`), and ath12k reset work queues. Main risks are state-machine misuse, consecutive crash/RDDM events, MSI/vector allocation assumptions, and suspend/resume ordering; the QRTR comment in `ATH12K_MHI_POWER_ON` is important because MHI mission mode must exist before IPC resume consumers run.
