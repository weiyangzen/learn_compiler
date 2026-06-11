# Research: sources/bpf-next/drivers/edac/mce_amd.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/mce_amd.c`
- Purpose: architecture-level AMD/Hygon MCE decoder that prints family/SMCA-specific text and optionally forwards DRAM ECC events to a separately registered EDAC decoder.
- Key symbols: `amd_register_ecc_decoder()`/`amd_unregister_ecc_decoder()` install a callback for ECC-specific handling; `fam_ops` selects legacy-family bank decoders; `decode_smca_error()` handles SMCA bank typing; `amd_decode_mce()` is the notifier entrypoint that prints status, syndrome, IPID, address, and error class.
- Dependencies/integration: early init hook, MCE decode chain registration, MSR reads for SMCA config, topology helpers for node IDs, and optional external decoder callback used by AMD memory-controller drivers.
- Risks/study notes: mostly reporting code, so correctness depends on the family/model and SMCA-bank tables staying aligned with hardware; non-SMCA families 0x17/0x18 explicitly reject in-kernel detailed decoding; pre-SMCA DRAM ECC special handling is concentrated in bank 4 while SMCA uses `UMC`/`UMC_V2` bank types.
