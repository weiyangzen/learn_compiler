# Research: sources/bpf-next/drivers/thunderbolt/dma_port.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/dma_port.c`
- Purpose: implements the Thunderbolt DMA-capable mailbox path used to access switch flash/NVM and issue maintenance commands even in safe mode.
- Important symbols/config:
  - `struct tb_dma_port` stores owning `tb_switch`, discovered DMA/NHI port, mailbox base, and a small scratch buffer.
  - Mailbox register layout is encoded by `MAIL_DATA`, `MAIL_IN`, `MAIL_OUT` and their bitfields; `DMA_PORT_TIMEOUT` and `DMA_PORT_RETRIES` control retry/poll behavior.
  - `dma_port_read()` / `dma_port_write()` wrap config channel transactions through `tb_cfg_request_*`.
  - `dma_find_port()` probes candidate ports `{3,5,7}` for `TB_TYPE_NHI`.
  - Public operations: `dma_port_flash_read()`, `dma_port_flash_write()`, `dma_port_flash_update_auth()`, `dma_port_flash_update_auth_status()`, `dma_port_power_cycle()`.
- Dependencies: `tb_cfg_request_sync`, `tb_route`, `tb_nvm_read_data`, `tb_nvm_write_data`, mailbox/status constants from `tb_regs.h`, switch/controller objects from `tb.h`.
- Integration role: this is the low-level flash transport used by NVM/DROM code for non-active flash writes, active region reads, auth/update sequencing, and switch power cycling.
- Risks:
  - Status mapping is intentionally narrow; unknown firmware status becomes `-EIO`.
  - Flash write path treats CSS header writes specially via `DMA_PORT_CSS_ADDRESS`; callers must respect size/address semantics.
  - Completion polling depends on mailbox bit clearing; firmware stalls surface as `-ETIMEDOUT`.
- Study notes: read this with `nvm.c` and `eeprom.c`; the design is “config-space mailbox as block device”, not direct memory-mapped flash access.
