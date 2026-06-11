# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/hif.h

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/hif.h`

Purpose: host interface abstraction layer for bus-specific transport implementations. It defines the HIF vtable and thin inline wrappers used by upper layers such as HTC, BMI, debug, and calibration paths.

Important symbols/configuration:
- `struct ath10k_hif_ops` is the core contract: DMA scatter-gather TX, diagnostic memory access, BMI exchange, start/stop, pipe mapping, MMIO access, power management, calibration fetch, and target info/log-mode hooks.
- `struct ath10k_hif_sg_item` is the transport-facing SG descriptor carrying DMA address, CPU VA, length, transfer id, and completion context.
- `enum ath_dbg_mode` names firmware logging transport modes.

Dependencies:
- Pulls in `core.h`, `bmi.h`, and `debug.h`; exposed methods use `struct ath10k`, `enum ath10k_firmware_mode`, and `struct bmi_target_info`.
- Inline wrappers assume `ar->hif.ops` is initialized by the bus backend.

Integration role:
- Decouples HTC/HTT/core logic from PCI/SDIO/etc. details.
- Encodes optional capabilities with NULL function pointers plus wrapper fallbacks such as `-EOPNOTSUPP` for `diag_write`, suspend/resume, EEPROM fetch, target info, and log mode.

Risks:
- Some wrappers call through unconditionally (`tx_sg`, `diag_read`, `exchange_bmi_msg`, `start`, `stop`, `map_service_to_pipe`, `get_free_queue_number`, `power_up`, `power_down`); missing ops would crash.
- `ath10k_hif_read32()` returns sentinel `0xdeaddead` on unsupported access, which can mask failures if callers do not validate it.
- This file is ABI-critical inside the driver: changes to function pointer semantics affect every bus backend.

Study notes:
- Treat this as the boundary between generic ath10k logic and transport drivers.
- The split between mandatory and optional ops is visible only by wrapper behavior, not by type annotations.
