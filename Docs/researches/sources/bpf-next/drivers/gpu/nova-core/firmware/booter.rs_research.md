# Research: sources/bpf-next/drivers/gpu/nova-core/firmware/booter.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware/booter.rs`
- Purpose: parses and patches the signed `booter_load` / `booter_unload` SEC2 firmware used to load the GSP firmware.
- Important symbols: `HsHeaderV2`, `HsFirmwareV2`, `HsSignatureParams`, `HsLoadHeaderV2`, `HsLoadHeaderV2App`, `BooterSignature`, `BooterFirmware`, `BooterKind`.
- Dependencies: `BinFirmware`, generic firmware type-state/signature patching, SEC2 Falcon, chipset logic, firmware file requests.
- Integration role: builds a `FalconDmaLoadable + FalconFirmware<Target=Sec2>` object consumed later by `sec2_falcon.load(...).boot(...)` during GSP bring-up.
- Risks: format parsing is offset-heavy and depends on multiple nested headers. Signature-selection logic uses hardware fuse version versus firmware metadata; mismatches fail boot. Chipset-based split between old/new booter layout is explicit because filenames/header versions do not distinguish them.
- Study notes: `boot_addr()` differs by platform: non-secure IMEM destination on older chips, secure source start otherwise.
