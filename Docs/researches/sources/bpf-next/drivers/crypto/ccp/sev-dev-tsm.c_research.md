# Research: sources/bpf-next/drivers/crypto/ccp/sev-dev-tsm.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tsm.c`
- Purpose: binds SEV-TIO to the generic PCI TSM/IDE framework, handling PF0 probing, SPDM exchange through DOE, IDE stream lifecycle, and connect/disconnect sequencing.
- Important symbols: `sev_tio_spdm_cmd()` loops between PSP TIO commands and PCI DOE responses; stream helpers (`stream_alloc/setup/enable/register/...`); `dsm_connect()` and `dsm_disconnect()` orchestrate IDE setup and SEV-TIO device session establishment.
- Dependencies/integration: depends on `sev-dev-tio.*`, PCI TSM/IDE APIs, DOE mailbox presence, and `sev_device->tsmdev`. `sev_tsm_init_locked()` registers a `tsm_dev` only after `sev_tio_init_locked()` succeeds.
- Risks: error unwind is multi-stage and touches firmware state plus IDE stream state. The code assumes traffic class 0 must be present. It also forces CFG/TEE settings on root/device IDE config, which is deliberate but invasive.
- Study notes: this is the integration layer, not the firmware protocol layer. Track `dsm_connect()` for the full end-to-end bring-up path.
