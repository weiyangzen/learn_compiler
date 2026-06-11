# Research: sources/bpf-next/drivers/thunderbolt/nvm.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/nvm.c`
- Purpose: common NVM management layer for routers and retimers: version parsing, image validation, nvram/nvmem registration, buffered writes, and generic block read/write helpers.
- Important symbols/config:
  - Global bounds: `NVM_MIN_SIZE`, `NVM_MAX_SIZE`, block chunk `NVM_DATA_DWORDS`.
  - Vendor dispatch:
    - `struct tb_nvm_vendor_ops` with `read_version`, `validate`, `write_headers`.
    - Switch vendor table covers Intel/ASMedia; retimer table covers Intel.
  - Intel switch logic:
    - `intel_switch_nvm_version()` calculates active region size and parses version.
    - `intel_switch_nvm_validate()` checks FARB/header placement, alignment, digital section size, and device ID match; safe mode relaxes device check.
    - `intel_switch_nvm_write_headers()` writes CSS headers first for pre-gen3.
  - ASMedia switch version parsing and Intel retimer validation/version parsing.
  - Public APIs: `tb_nvm_alloc/free`, `tb_nvm_read_version`, `tb_nvm_validate`, `tb_nvm_write_headers`, `tb_nvm_add_active`, `tb_nvm_add_non_active`, `tb_nvm_write_buf`, `tb_nvm_read_data`, `tb_nvm_write_data`.
- Dependencies: NVMem framework, IDA, switch/retimer flash read APIs, `dma_port_flash_write()` for Intel header writes.
- Integration role: abstraction layer above raw flash transports and below user-visible NVMem devices / firmware update flows.
- Risks:
  - `tb_nvm_write_data()` copies only `nbytes` into `data + offset` without zero-initializing the local stack buffer; unaligned partial writes may carry stale bytes unless callers naturally write full words.
  - Validation is vendor-specific and conservative; unsupported vendor IDs disable firmware upgrade with `-EOPNOTSUPP`.
  - Safe-mode behavior changes active-region assumptions.
- Study notes: split into three concerns: vendor dispatch, NVMem registration, generic chunked flash I/O helpers.
