# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.h

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.h`
- Purpose: central hardware contract for the driver. It defines descriptor bit layouts, firmware version encoding/minimums, PCI IDs, mailbox descriptor format, and the full CSR/register map used by queueing, interrupt, parser/classifier, MAC/PCS/PTP, PCIe, and mailbox code.
- Important symbols/configuration: `CSR_BIT`/`CSR_GENMASK` and `DESC_BIT`/`DESC_GENMASK` normalize 32-bit CSR vs 64-bit descriptor fields; `FW_VER_CODE()` plus `MIN_FW_VER_CODE`, `MIN_FW_VER_CODE_LOG`, `MIN_FW_VER_CODE_HIST` gate firmware features; `FBNIC_QUEUE(n)` and per-queue offsets define the queue ABI; `FBNIC_IPC_MBX()` and mailbox descriptor masks define BAR4 FW messaging.
- Dependencies: kernel bitfield helpers (`GENMASK`, `FIELD_PREP`, `BIT_ULL`), `PAGE_SIZE`, and many users in `fbnic_fw.c`, `fbnic_irq.c`, `fbnic_ethtool.c`, `fbnic_debugfs.c`, and stats code rely on these exact masks/offsets.
- Integration role: all low-level MMIO reads/writes and descriptor decoding are built on this header; it is the shared vocabulary between software rings, firmware mailbox, stats collection, self-tests, and debug output.
- Risks: this file is ABI-like for the device. Any mask/index mistake corrupts descriptor parsing, queue control, or mailbox synchronization. A few computed fragment masks (`FBNIC_BD_*`) are page-size sensitive, so platform assumptions matter.
- Study notes: read it in layers: descriptor formats first, then interrupt/global blocks, then queue registers, then BAR4 mailbox/OTP. The section delimiter macros are useful for understanding hardware address regions and reg dump coverage.
