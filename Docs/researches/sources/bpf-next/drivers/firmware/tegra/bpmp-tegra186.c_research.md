# Research: sources/bpf-next/drivers/firmware/tegra/bpmp-tegra186.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/bpmp-tegra186.c`
- Purpose: Tegra186-class BPMP transport backend using Tegra IVC queues plus mailbox doorbells, also reused for Tegra194/234/264.
- Important symbols: `struct tegra186_bpmp` stores shared-memory mappings for TX/RX and the mailbox client; `tegra186_bpmp_channel_init()` builds one-frame IVC channels from SoC offsets; `tegra186_bpmp_dram_init()` maps reserved DRAM, `tegra186_bpmp_sram_init()` allocates SRAM pool buffers, and `tegra186_bpmp_reset_channels()` drives the IVC reset handshake.
- Dependencies/integration: consumes `soc/tegra/ivc.h`, reserved-memory or `shmem` genpools from DT, mailbox/HSP infrastructure, and BPMP channel layout from the core’s `tegra_bpmp_soc` data.
- Risks/study notes: reset uses a busy loop over `tegra_ivc_notified()`; SRAM allocation and teardown are hard-coded to `4096`-byte halves; DRAM mode requires at least `8 KiB` reserved and splits it into TX/RX 4 KiB windows.
