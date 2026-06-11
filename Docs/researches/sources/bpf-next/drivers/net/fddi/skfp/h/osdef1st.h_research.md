# Research: sources/bpf-next/drivers/net/fddi/skfp/h/osdef1st.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/osdef1st.h`
- Purpose/integration: Linux-first OS adaptation layer loaded before generic headers; selects PCI/tag-mode assumptions, ESS support, descriptor counts, byte order, and OS-specific descriptor tails.
- Important symbols/deps: defines `USE_CAN_ADDR`, `MB_OUTSIDE_SMC`, `SYNC`, `ESS`, `SMT_PANIC(...)`, RX/TX descriptor counts, and `struct s_txd_os`/`s_rxd_os` with `sk_buff` and `dma_addr_t`.
- Risks/study notes: this file fixes major feature surface at compile time; `SBA` is intentionally disabled while `ESS` remains enabled, so only end-station allocation paths are present; AIX byte-swap macros are repurposed for Linux DMA descriptor endianness, which is non-obvious but critical.
