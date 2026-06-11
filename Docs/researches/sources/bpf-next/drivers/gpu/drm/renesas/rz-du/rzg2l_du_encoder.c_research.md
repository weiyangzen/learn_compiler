# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.c`
- Purpose: creates DRM encoders for DU outputs and attaches either a panel bridge or an external bridge found from device tree.
- Important symbols: `rzg2l_du_encoder_count_ports()` distinguishes single-port panel DTs, `rzg2l_du_encoder_mode_valid()` caps `DPAD0` at 83.5 MHz, and `rzg2l_du_encoder_init()` allocates the encoder, attaches the bridge, and creates a bridge connector.
- Dependencies/configuration: relies on DRM bridge/panel/of helpers and output routing from `rzg2l_du_drv.h`.
- Integration role: converts DT-described downstream entities into DRM encoder/connector chains anchored on the DU.
- Risks: DPAD panel detection is heuristic (`count_ports == 1`); non-panel one-port topologies would be misclassified in this logic.
- Study notes: connector creation is bridge-centric; there is no custom connector implementation here.
