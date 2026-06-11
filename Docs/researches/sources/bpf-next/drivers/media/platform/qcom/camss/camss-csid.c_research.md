# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.c`
Purpose: Common CSID subdevice layer: format tables, clock-rate selection, power/stream control, pad format negotiation, test-pattern control, resource initialization, link setup, and entity registration.

Important symbols/configuration: `formats_4_1`, `formats_4_7`, `formats_gen2` map media-bus codes to CSI-2 DT/decode/bpp/spp metadata; `csid_set_clock_rates()` derives CSI clock requirements from sink format and lane count; `csid_set_power()` sequences parent device get/put, runtime PM, regulators, clocks, IRQ enable, reset, and version read; `csid_set_stream()` triggers revision-specific `configure_stream()` when VC state changed; `csid_try_format()`/`csid_set_format()` keep sink and source pads synchronized except when testgen drives source independently; `csid_link_setup()` updates `phy.csiphy_id`, lane count/assignment, and enabled VC bitmask from media links.

Dependencies/integration: Central glue between V4L2 subdev core/pad ops, CAMSS resource tables, CSIPHY link state, revision-specific `csid_hw_ops`, clocks/regulators/PM, and media-controller graph setup.

Risks: `phy.need_vc_update` gates hardware reprogramming, so link/format changes must correctly toggle it. Source pad handling for multiple VCs is inferred from pad index minus one, making pad numbering part of the ABI. Clock-rate selection depends on sensor-reported link frequency and may choose highest rate when unavailable.

Study notes: This is the architectural hub for all CSID revisions; the per-revision files mostly fill in `hw_ops` register programming under this shared lifecycle.
