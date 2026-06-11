# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-internal-sd.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-internal-sd.c`
- Purpose: declarative registry for IPU-internal subdevices and their static media links, plus synchronous register/unregister orchestration once a CSI subdevice appears.
- Key symbols: `int_subdev[]` is the core table, mapping group IDs, optional register/unregister callbacks, and source-pad link topology for CSI, VDIC, PRP, PRPENC, and PRPVF blocks.
- Registration flow: `imx_media_register_ipu_internal_subdevs()` discovers the IPU from the bound CSI, registers missing synchronous subdevices for that IPU, then calls `create_ipu_internal_links()` to materialize all predefined pad links.
- Dependencies/integration: relies on external helpers `imx_media_vdic_register()` and `imx_media_ic_register()` plus `imxmd->sync_sd[ipu_id][slot]` storage in `struct imx_media_dev`. CSI subdevices themselves are treated as already registered.
- Risks/study notes: topology is hard-coded and assumes at most two IPUs plus fixed pad indices. Error unwind unregisters only subdevices that expose `sync_unregister`, so CSI nodes remain owned elsewhere by design.
