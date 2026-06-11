# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.c`
- Purpose: implements the QMI control plane used to negotiate firmware capabilities, memory layout, board/calibration data download, M3 firmware handoff, WLAN mode/config requests, and asynchronous firmware lifecycle events.
- Important symbols/config: large `qmi_elem_info` tables define the on-wire schema for host capability, indication registration, memory request/response, device info, target capability, BDF download, M3 info, WLAN mode/config/ini, and readiness indications; global module param `ath11k_cold_boot_cal`; platform capability bits like `PLATFORM_CAP_PCIE_GLOBAL_RESET`.
- Dependencies: Linux QMI/QRTR stack, firmware loader, DT reserved memory/ioremap, DMA allocation, ath11k core/HIF/debug, and workqueues. It also interacts with MHI-backed firmware bundles via `ab->fw.*`.
- Integration role: `ath11k_qmi_init_service()` creates the QMI handle, lookup, and ordered event workqueue; callbacks translate QMI indications into internal events; `ath11k_qmi_driver_event_work()` sequences higher-level actions such as host-cap send, memory response, BDF download, M3 info send, cold-boot calibration, and final `ath11k_core_qmi_firmware_ready()`.
- Risks/study notes: this is the main firmware boot/recovery state machine. Key subtleties are delayed memory allocation fallback for large contiguous requests, fixed-memory-region vs DMA-allocation paths, hybrid-bus BAR remap via device-info QMI, and the split between FW_READY and FW_INIT_DONE handling. Read this together with `qmi.h` and `pci.c` to understand bring-up ordering.
