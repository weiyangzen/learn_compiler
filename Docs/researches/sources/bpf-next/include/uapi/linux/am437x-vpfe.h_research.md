# Research: sources/bpf-next/include/uapi/linux/am437x-vpfe.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/am437x-vpfe.h`
- Purpose: TI AM437x VPFE/CCDC private V4L2 configuration ABI for raw capture.
- Important symbols/configuration: enums for raw data width, black clamp sample size/line count, A-law gamma width; config structs `vpfe_ccdc_a_law`, `vpfe_ccdc_black_clamp`, `vpfe_ccdc_black_compensation`, `vpfe_ccdc_config_params_raw`; private ioctl `VIDIOC_AM437X_CCDC_CFG`.
- Dependencies/integration: extends V4L2 via a driver-private ioctl over `videodev2.h`.
- Risks: explicitly marked experimental and subject to change; ioctl payload type is declared as `void *`, so userspace must know the real struct shape out of band.
- Study notes: useful mainly for board-/sensor-specific capture setup, not generic V4L2 applications.
