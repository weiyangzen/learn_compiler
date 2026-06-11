# Research: sources/bpf-next/drivers/gpu/nova-core/falcon.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/falcon.rs`
- Purpose: generic Falcon microcontroller support layer, abstracting firmware formats, PIO/DMA loading, boot ROM setup, mailbox I/O, and HAL-dispatched reset/start behavior.
- Important symbols: many bounded enums (`FalconCoreRev`, `FalconSecurityModel`, `FalconModSelAlgo`, `DmaTrfCmdSize`, `PeregrineCoreSelect`, `FalconFbifTarget`, `FalconFbifMemType`), memory-type enum `FalconMem`, traits `FalconEngine`, `FalconDmaLoadable`, `FalconPioLoadable`, `FalconFirmware`, and core struct `Falcon<E>`.
- Dependencies: chipset-specific HAL (`falcon::hal`), BAR0 register API, DMA/coherent allocation APIs, polling, and `regs`.
- Integration role: shared execution engine for both GSP and SEC2 Falcons; higher-level boot flows build firmware objects implementing the traits, then call `reset`, `load`, `boot`, etc.
- Risks: many hardware constraints are enforced manually: 256-byte DMA granularity, 49-bit DMA address limit, PIO data 4-byte alignment. `dma_load` only loads secure IMEM + DMEM; non-secure IMEM on special platforms is handled through firmware descriptors or PIO adapter paths.
- Study notes: separate the three concerns when reading: firmware metadata traits, transport methods (PIO/DMA), and per-chipset HAL callbacks.
