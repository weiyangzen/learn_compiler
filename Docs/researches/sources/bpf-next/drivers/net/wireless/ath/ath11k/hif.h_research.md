# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hif.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hif.h`
- **Purpose:** Host Interface abstraction layer. It defines the bus/transport operations that the rest of ath11k uses for MMIO, lifecycle control, MSI discovery, CE interrupt control, and optional bulk reads/coredumps.
- **Important symbols/config:** `struct ath11k_hif_ops` is the vtable. Inline wrappers like `ath11k_hif_read32()`, `ath11k_hif_write32()`, `ath11k_hif_start()`, `ath11k_hif_map_service_to_pipe()`, and MSI helpers normalize optional-vs-required operations.
- **Dependencies/integration:** Includes `core.h` and depends on `struct ath11k_base`. This file is used directly by HAL TX code for register programming and by HTC for service-to-pipe mapping and lifecycle control.
- **Integration role:** It isolates hardware/bus-specific implementations from higher transport and HAL logic. Callers usually see only these wrappers, not the concrete PCI/AHB/etc. backend.
- **Risks/study notes:** Some wrappers guard optional ops and return `-EOPNOTSUPP` or no-op; others dereference ops unconditionally (`read32`, `write32`, `start`, `stop`, IRQ toggles), so backend initialization must be complete before use. When tracing control flow, treat HIF as the lowest software-visible boundary before actual bus access.
