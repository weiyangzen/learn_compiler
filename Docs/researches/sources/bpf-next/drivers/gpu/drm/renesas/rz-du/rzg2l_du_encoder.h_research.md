# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.h`
- Purpose: declares the thin RZ/G2L encoder wrapper and init helper.
- Important symbols: `struct rzg2l_du_encoder` adds only the `output` enum to a `drm_encoder`; `to_rzg2l_encoder()` converts back.
- Dependencies/configuration: coupled to output routing enum from the driver header.
- Integration role: small type wrapper used mainly to recover output type during mode validation and routing setup.
- Risks: none beyond standard wrapper usage.
- Study notes: the minimal wrapper reflects that most encoder behavior is delegated to downstream bridges.
