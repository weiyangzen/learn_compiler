# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer_private.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer_private.h`
- Private companion header for `hw_sequencer.h`; adds internal workarounds (`struct dce_hwseq_wa`, `struct hwseq_wa_state`), the private implementation vtable `struct hwseq_private_funcs`, and the concrete `struct dce_hwseq`.
- The private vtable covers lower-level sequencing pieces not exposed in the public contract: stream/plane disconnect, power gating, ODM updates, pipe programming, HDR setup, MALL config, DCCG interaction, and wait/update helpers. `struct dce_hwseq` carries register tables plus framebuffer aperture state (`fb_base`, `fb_top`, `fb_offset`, `uma_top`).
- Integration/risk notes: this is the ASIC-specific implementation anchor behind the public HWSS interface. Study it together with `hw_sequencer.h` to separate public orchestration from internal per-generation machinery. Risks are WA state bugs, sequence/public-private divergence, and implicit coupling to register/mask tables not shown here.
