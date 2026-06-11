# Research: sources/bpf-next/drivers/scsi/advansys.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/advansys.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/advansys.c/chunk-7f588b5f36f4-00001-of-00002_research.md` |
| 2 | 262144-345401 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/advansys.c/chunk-7f588b5f36f4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7f588b5f36f4-00001-of-00002`

## `sources/bpf-next/drivers/scsi/advansys.c`

Partial view: bytes 0-262144 of the AdvanSys Linux SCSI host adapter driver.

**Purpose**

This file implements a Linux kernel SCSI host driver for AdvanSys / ConnectCom adapters. The visible chunk covers both “narrow” ASC-style adapters and “wide” ADV-style PCI adapters, including register definitions, EEPROM layouts, firmware loading, device initialization, interrupt handling, SCSI command construction, DMA mapping, scatter-gather setup, reset handling, `/proc` reporting, and SCSI mid-layer integration.

**Important Symbols And Configuration**

- Driver identity:
  - `DRV_NAME "advansys"`
  - `ASC_VERSION "3.5"`
  - `ADVANSYS_STATS` enabled.
  - `ADVANSYS_DEBUG` disabled by default.

- Adapter families:
  - Narrow ASC path uses `ASC_DVC_VAR`, `ASC_DVC_CFG`, `ASC_SCSI_Q`, `ASC_SG_HEAD`, `ASC_QDONE_INFO`.
  - Wide ADV path uses `ADV_DVC_VAR`, `ADV_DVC_CFG`, `ADV_SCSI_REQ_Q`, `ADV_CARR_T`, `adv_req_t`, `adv_sgblk_t`.

- Hardware IDs:
  - Vendor `PCI_VENDOR_ID_ASP`
  - Devices include `ASP_1200A`, `ABP940`, `ABP940U`, `ABP940UW`, `38C0800`, `38C1600`.

- Board state:
  - `struct asc_board` is the central per-host private structure stored via `shost_priv()`.
  - Contains common SCSI host data, narrow/wide device variables, EEPROM config unions, statistics, narrow SDTR state, wide MMIO/SG/request allocation state, and BIOS metadata.

- Command-private state:
  - `struct advansys_cmd` stores a DMA handle for sense-buffer mapping.
  - Accessed by `advansys_cmd()` via `scsi_cmd_priv()`.

- Firmware blobs requested:
  - Narrow: `advansys/mcode.bin`
  - Wide ASC3550: `advansys/3550.bin`
  - Wide ASC38C0800: `advansys/38C0800.bin`
  - Wide ASC38C1600: `advansys/38C1600.bin`

- SCSI entry points visible:
  - `advansys_queuecommand_lck()` and `DEF_SCSI_QCMD(advansys_queuecommand)`
  - `advansys_reset()`
  - `advansys_biosparam()`
  - `advansys_sdev_configure()`
  - `advansys_interrupt()`

**Dependencies**

- Kernel infrastructure:
  - PCI, ISA, EISA, firmware loading, DMA mapping, DMA pools, spinlocks, procfs/seq_file, interrupt handling, memory allocation, MMIO and port I/O.
- SCSI mid-layer:
  - `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`
  - queue tags via `scsi_cmd_to_rq(scp)->tag`
  - `scsi_dma_map()`, `scsi_dma_unmap()`
  - `scsi_done()`, `scsi_change_queue_depth()`
  - status helpers such as `set_host_byte()` and `set_status_byte()`.
- Hardware ABI:
  - Large sets of fixed register offsets, LRAM offsets, queue field offsets, EEPROM word layouts, microcode variable locations, command/status constants, and carrier formats.

**Integration Role**

This chunk bridges Linux SCSI requests to AdvanSys firmware queues.

For narrow boards, `asc_build_req()` builds an `ASC_SCSI_Q`, maps the sense buffer and SG list, then `AscExeScsiQueue()` allocates chip LRAM queue entries and writes command/SG descriptors through port I/O. Completion flows through `AscISR()`, `AscIsrQDone()`, and `asc_isr_callback()`.

For wide boards, `adv_build_req()` fills a persistent indexed `adv_req_t`, maps the sense buffer and data SG list, builds chained `ADV_SG_BLOCK`s from a DMA pool, then `AdvExeScsiQueue()` links a carrier into the firmware ICQ. Completion flows through `AdvISR()` and `adv_isr_callback()` using carrier response queues and `scsi_host_find_tag()`.

Initialization loads firmware into adapter memory, verifies checksums, writes microcode variables, configures termination/cable handling, builds carrier free lists, sets queue stopper carriers, enables interrupts, and optionally resets the SCSI bus.

The `/proc` code reports board/device/EEPROM/runtime state, including negotiated transfer settings, queue limits, queue-full history, BIOS version, and driver statistics.

**Risks And Sharp Edges**

- ABI fragility is high. Many structures are consumed directly by firmware or mapped to EEPROM/LRAM layouts. Comments explicitly warn not to reorder or resize microcode-visible fields such as `ADV_SCSI_REQ_Q`.
- Endianness is manually managed with `__le32`, `cpu_to_le32()`, `le32_to_cpu()`, and custom LRAM copy helpers. Mistakes here would corrupt DMA addresses, SG lengths, or firmware queues.
- DMA cleanup paths are delicate:
  - Sense buffers are mapped separately from data SG mappings.
  - Some failure paths in visible code return `ASC_BUSY` after mapping sense buffers or SG lists; study cleanup carefully in the remainder before changing behavior.
- `advansys_info()` uses a static buffer and the file FIXME notes it is unsafe against simultaneous callers.
- Interrupt paths rely on host locks and internal reentrancy guards such as `is_in_int` and `in_critical_cnt`.
- Some timeout paths use `BUG()` or `BUG_ON()`, including idle command timeout and debug SG validation.
- Hardware reset and initialization use busy delays (`udelay`, `mdelay`) including second-scale waits.
- `AdvBuildCarrierFreelist()` contains a suspicious `if (i == carr_num)` inside a loop bounded by `i < carr_num`, making that branch unreachable in the visible chunk.
- The code distinguishes narrow max CDB length 12 and wide max CDB length 16; command length handling must preserve that split.
- Several comments preserve legacy assumptions, such as BIOS LRAM surviving chip reset and special 16 KB microcode for ASC38C1600 Rev.3.

**Study Notes**

- Start with `struct asc_board`; it explains how one Linux host maps to either the narrow or wide implementation.
- The main command path is:
  - `advansys_queuecommand_lck()`
  - `asc_execute_scsi_cmnd()`
  - `asc_build_req()` + `AscExeScsiQueue()` for narrow, or `adv_build_req()` + `AdvExeScsiQueue()` for wide.
- The main completion path is:
  - `advansys_interrupt()`
  - `AscISR()` / `AdvISR()`
  - `asc_isr_callback()` / `adv_isr_callback()`
  - `asc_scsi_done()`
- Firmware and hardware state are configured through fixed LRAM offsets such as `ASC_MC_*` for wide adapters and `ASCV_*` for narrow adapters.
- Narrow SG handling packs SG entries into chip queue blocks with `ASC_SG_LIST_PER_Q == 7`; wide SG handling chains DMA-pool `ADV_SG_BLOCK`s with `NO_OF_SG_PER_BLOCK == 15`.
- Queue depth and transfer negotiation are adjusted per device in `advansys_narrow_sdev_configure()` and `advansys_wide_sdev_configure()`.
- The visible chunk ends mid-function at `AscInitAscDvcVar()`, so narrow device-variable initialization and later probe/remove/module registration code are not visible here.

### Chunk 2: `chunk-7f588b5f36f4-00002-of-00002`

## `sources/bpf-next/drivers/scsi/advansys.c`

This chunk covers AdvanSys SCSI adapter initialization, EEPROM handling, board discovery, resource setup/teardown, and module registration for narrow and wide boards across VLB, EISA, and PCI buses.

Important symbols and flow:
- Narrow-board EEPROM/config path: `AscReadEEPWord()`, `AscGetEEPConfig()`, `AscSetEEPConfig()`, `AscInitFromEEP()`, `AscInitGetConfig()`, `AscInitSetConfig()`.
- Wide-board EEPROM/config path under `CONFIG_PCI`: default EEPROM structs for `3550`, `38C0800`, `38C1600`; field-endianness masks like `ADVEEP_38C1600_Config_Field_IsChar`; read/write helpers `AdvReadEEPWord()`, `AdvSet*EEPConfig()`, `AdvGet*EEPConfig()`, and init mappers `AdvInitFrom*EEP()`.
- SCSI integration: `advansys_template` wires the driver into the SCSI mid-layer with `queuecommand`, reset, BIOS geometry, device configuration, and private command size.
- Board setup: `advansys_board_found()` configures device-private state, reads EEPROM-derived queue/termination/ID data, sets `Scsi_Host` limits, requests IRQs, initializes chip firmware/microcode paths, adds the host, and starts scanning.
- Resource lifecycle: `advansys_wide_init_chip()`, `advansys_wide_free_mem()`, `advansys_release()`, bus-specific probe/remove functions.
- Bus registration: VLB via `isa_driver`, EISA via `eisa_driver`, PCI via `pci_driver`; module init/exit registers/unregisters them in order.
- Firmware ABI declarations: `MODULE_FIRMWARE()` names `advansys/mcode.bin`, `3550.bin`, `38C0800.bin`, and `38C1600.bin`.

Dependencies and integration role:
- Heavily tied to Linux kernel SCSI, PCI, EISA, ISA, DMA, I/O-port, MMIO, IRQ, and firmware infrastructure.
- Uses many hardware helper routines/macros defined outside this chunk, including register accessors, LRAM accessors, chip reset/init routines, EEPROM constants, queue limits, and board type predicates.
- `CONFIG_PCI`, `CONFIG_ISA`, and `CONFIG_PROC_FS` gate major feature paths.
- EEPROM contents directly configure SCSI ID, queue depth, disconnect/tagging, synchronous/wide transfer capabilities, termination, BIOS control, reset wait, and serial data.

Risks and sharp edges:
- EEPROM checksum failure can trigger automatic EEPROM rewrite, so init has persistent hardware side effects.
- Endianness handling depends on parallel “field is char” structs staying exactly layout-compatible with EEPROM config structs.
- `AdvWaitEEPCmd()` calls `BUG()` if EEPROM command completion times out, making a hardware fault fatal.
- Probe cleanup is complex across partially initialized resources; the EISA failure path visibly uses `kfree()` on `Scsi_Host *` entries rather than the normal release path.
- Several delays use `mdelay()`, including long reset/EEPROM waits, so probe/init can busy-wait.
- Queue and scatter-gather limits are derived from EEPROM but clamped; bad EEPROM values may still affect host behavior before/around correction.

Study notes:
- Read this chunk as the bridge between low-level adapter EEPROM/register state and Linux `Scsi_Host` registration.
- Narrow boards use I/O ports; wide PCI boards use MMIO via `pci_ioremap_bar()` plus DMA-coherent carrier/request memory.
- The three wide EEPROM formats are similar but differ in SDTR speed encoding, termination fields, and PCI subsystem/default handling.
- `advansys_board_found()` is the central integration point: most bus-specific probes only allocate a host, set basic board fields, then delegate to it.
