# Research: sources/bpf-next/include/video/imx-ipu-v3.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/imx-ipu-v3.h`
Purpose: central public interface for the i.MX IPU v3 display/capture/image-conversion stack. It defines shared enums (`ipuv3_type`, rotation/color/motion, CSI destinations, IC tasks, channel IDs/IRQs), core data structs (`ipu_di_signal_cfg`, `ipu_rgb`, `ipu_image`, `ipu_ic_*`, `ipu_client_platformdata`), and a broad API surface for IDMAC, CPMEM, DC/DI/DMFC/DP/PRG/CSI/IC/VDI/SMFC control. Dependencies are extensive (`linux/types.h`, V4L2, DRM color mgmt, OF, fb, videomode); integration role is cross-subsystem glue between media and display drivers; risks are magic numeric channel mappings, resource-pairing requirements (`get`/`put`), and helper APIs that assume callers already validated formats and DMA layout. Study note: read it by subsystem block, not top-to-bottom, because each function cluster maps cleanly to a hardware unit.
