# Research: sources/bpf-next/drivers/gpu/nova-core/firmware/fwsec.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware/fwsec.rs`
- Purpose: extracts, patches, signs, and runs FWSEC, the high-secure GSP Falcon firmware that creates WPR2 and validates/copies VBIOS content.
- Important symbols: DMEM app-interface structs (`FalconAppifHdrV1`, `FalconAppifV1`, `FalconAppifDmemmapperV3`), command payload structs (`ReadVbios`, `FrtsRegion`, `FrtsCmd`), `FwsecCommand`, `Bcrt30Rsa3kSignature`, `FwsecFirmware`.
- Dependencies: BIOS parser (`Vbios`), generic Falcon/GSP types, firmware descriptor abstraction, firmware type-state/signature patching.
- Integration role: first secure GSP-side step in boot; produces a `FalconDmaLoadable` firmware object and can run it directly on newer chips.
- Risks: firmware patching mutates internal DMEM structures in-place based on hardcoded app ID `DMEMMAPPER`; if firmware format changes, boot fails with `ENOTSUPP`/`EINVAL`. Signature selection depends on bitmask matching between descriptor and fused version.
- Study notes: direct `run()` is only valid on chipsets not requiring the separate FWSEC bootloader; that split is important.
