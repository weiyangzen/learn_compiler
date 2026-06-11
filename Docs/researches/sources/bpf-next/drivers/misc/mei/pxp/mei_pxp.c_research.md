# Research: sources/bpf-next/drivers/misc/mei/pxp/mei_pxp.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/pxp/mei_pxp.c`
- Purpose: MEI client-bus translation layer for PXP services, exporting `i915_pxp_component_ops` so graphics code can exchange PXP messages with ME firmware.
- Important symbols: retry/reset helper `mei_pxp_reenable()`, transport ops `mei_pxp_send_message()`, `mei_pxp_receive_message()`, GSC path `mei_pxp_gsc_command()`, component master ops, GUID `MEI_GUID_PXP`.
- Dependencies: MEI client bus, Linux component framework, DRM i915 component/PXP TEE interfaces, PCI topology checks.
- Integration role: binds to a PXP MEI client UUID, enables the client, allocates an `i915_pxp_component`, and registers itself as a component master to bind with an Intel display/GPU requester.
- Error handling: send/recv retry by disabling and re-enabling the MEI client on `-ENOMEM`, `-ENODEV`, or `-ETIME`; receive retries once on `-ENOMEM` after `msleep(20)`.
- Risks: resetting the whole MEI client channel as generic recovery may affect outstanding state; topology matching assumes specific PCI parent/grandparent relationships for dgfx vs PCH cases; component state lives in `mei_cldev` drvdata and must be cleaned consistently.
- Study notes: compare its component matching to `mei_lb.c`; both use MEI as a service provider into the DRM component ecosystem, but the PXP path also exposes scatter-gather GSC commands.
