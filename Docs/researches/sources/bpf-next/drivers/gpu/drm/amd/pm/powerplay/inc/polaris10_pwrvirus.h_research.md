# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h`
- Purpose: embeds a Polaris10 “power virus” workload as static command streams and DFY sections for low-level GPU/CP programming, likely used for stress/power validation paths rather than normal PM policy.
- Important symbols: `PWR_Command_Table` maps register writes as `{ data, reg }`; `PWR_DFY_Section` packages DFY control/address/size plus inline payload; `pwr_virus_table_pre`, `pwr_virus_section1`..`section6`, and `pwr_virus_table_post` define the whole sequence.
- Configuration content: the file hardcodes MEC microcode writes (`mmCP_HYP_MEC{1,2}_UCODE_*`), CP/HQD/MQD setup, DFY memory images at fixed GPU addresses, and large opaque instruction/data blobs. `dfy_size` values are part of the loader contract.
- Dependencies: depends on external register-name macros like `mmRLC_CNTL`, `mmCP_MEC_CNTL`, `mmCP_HQD_*`, `mmSRBM_GFX_CNTL`; those are not defined here, so inclusion order matters.
- Integration role: this is effectively binary tooling content expressed in C source. Callers can iterate the pre/post tables and upload the DFY sections verbatim into GPU-visible memory/registers.
- Risks: this is highly hardware-specific opaque data; accidental edits are almost impossible to review semantically; array contents, addresses, and `dfy_size` must stay in sync; register ordering looks critical; sentinel `{..., 0xFFFFFFFF}` termination is an implicit protocol callers must honor.
- Study notes: treat this as firmware-like payload, not normal logic. The actionable structure is the sequencing: pre-register programming, DFY section uploads, then HQD/MQD queue activation in `pwr_virus_table_post`.
