# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.h

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ptp.h`
- Purpose and symbols: declares PTP/GPIO limits and state for LAN743x: GPIO counts, event channel counts, EXTS/PEROUT sizing, timeout, ISR/open/close/hwtstamp entry points, and runtime structs `lan743x_gpio`, `lan743x_ptp_perout`, `lan743x_extts`, `lan743x_ptp`.
- Integration, risks, study notes: this header defines the concurrency model (`command_lock`, `tx_ts_lock`) and the fixed timestamp queue ABI used by the `.c` file. Study the queue fields and perout/extts arrays first; they explain most of the behavior and resource limits visible in `lan743x_ptp.c`.
