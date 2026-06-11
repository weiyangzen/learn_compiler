# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss.c

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss.c`
Purpose: CAMSS top-level driver. It declares SoC resource tables, probes the platform device, initializes subdevices, links the media graph, manages async sensor binding, runtime PM/interconnects, and exposes shared helper functions.

Important symbols/configuration:
- Massive static `camss_subdev_resources` tables encode per-SoC clocks, rates, MMIO names, IRQ names, power-domain flags, VFE/CSID backends, format sets, and ICC bandwidth presets.
- `camss_add_clock_margin()`, `camss_enable_clocks()`, `camss_disable_clocks()` are shared infra helpers.
- Media-graph helpers: `camss_find_sensor_pad()`, `camss_get_link_freq()`, `camss_get_pixel_clock()`.
- Parent device mediation for CSID/VFE coupling: `camss_pm_domain_on/off()`, `vfe_parent_dev_ops_*`.
- Endpoint parsing and notifier: `camss_parse_endpoint_node()`, `camss_parse_ports()`, async notifier callbacks.
- Core lifecycle: `camss_init_subdevices()`, `camss_register_entities()`, `camss_link_entities()`, `camss_probe()`, `camss_remove()`.
- Runtime PM bandwidth programming: `camss_runtime_suspend()` / `camss_runtime_resume()`.
- Dispatch shims: `camss_reg_update()` routes to CSID; `camss_buf_done()` routes to VFE.

Dependencies:
- Pulls together all CAMSS modules: CSIPHY, CSID, ISPIF, VFE, media/V4L2, interconnect, PM domains, and DT graph parsing.

Integration role:
- This is the platform glue and configuration source of truth. VFE resource entries here select `vfe_ops_4_1`, `vfe_ops_170`, `vfe_ops_gen3`, format tables, line counts, lite/full variants, VBIF presence, and clock constraints.

Risks:
- Resource tables are large and hand-maintained; mismatched `reg` names, IRQ names, or clock arrays would fail probe or misprogram hardware.
- `camss_reg_update()` assumes `hw_id` indexes both CSID and VFE spaces meaningfully; newer Gen3 VFE code depends on that routing.
- Graph linking is broad: many all-to-all pad links are created, so correctness relies on later link enablement and format negotiation.
- Power-domain handling mixes legacy index-based attachment and name-based attachment, with fallback semantics that depend on DT shape.

Study notes:
- For subset A, this file is the architectural map: start from `*_resources` for a target SoC, then read the selected VFE backend.
- The visible split is clear: `camss.c` owns topology/resources, VFE code owns capture/runtime behavior.
