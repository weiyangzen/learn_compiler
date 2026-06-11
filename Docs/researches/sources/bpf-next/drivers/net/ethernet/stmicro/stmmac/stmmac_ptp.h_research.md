# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.h

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.h`
- Purpose: register map and public PTP declarations shared by the PTP implementation and other stmmac code.
- Important symbols: PTP register offsets (`PTP_TCR`, `PTP_SSIR`, `PTP_TAR`, `PTP_ACR`, etc.), timestamp control bits, auxiliary snapshot bits, and clock offset constants for XGMAC/GMAC4/GMAC3.
- Dependencies: forward declarations for `ptp_clock_info`, `ptp_clock_request`, and `stmmac_priv`.
- Integration role: declares `dwmac1000_ptp_enable()`, `dwmac1000_get_ptptime()`, `dwmac1000_timestamp_interrupt()`, plus the exported `ptp_clock_info` templates.
- Study note: this header is hardware-facing; it is the ABI layer between generic PTP code and MAC register programming.
