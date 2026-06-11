# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.c

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.c`
Purpose: builds the IPU3 CSS parameter payloads that firmware consumes while streaming. This file is the main “ABI packer” for scaler/output-system configuration, 3A/statistics accelerator schedules, late-bound ISP memories, and default GDC warp tables.

Important symbols/configuration:
- `struct imgu_css_scaler_info` carries computed scaler phase/padding/crop state reused across OSYS stripe calculations.
- `imgu_css_scaler_setup_lut()`, `imgu_css_scaler_calc()`, and helpers derive scaler coefficient LUTs, `phase_step`, padding, crop, and output dimensions from input/target sizes.
- `imgu_css_osys_calc_frame_and_stripe_params()` and `imgu_css_osys_calc()` translate pipe formats/resolutions into `imgu_abi_osys_config`, formatter params, scaler params, stripe boundaries, and block/chunk sizes.
- `imgu_css_shd_ops_calc()` and `imgu_css_acc_process_lines()` generate firmware operation lists for SHD/AF/AWB/AWB_FR accelerators, respecting per-set capacity limits and handshake sequencing.
- `imgu_css_cfg_acc()` is the top-level accelerator config builder. It merges user overrides (`use` flags), previous params, and defaults, then computes stripe-dependent AE/AWB/AF/AWB_FR layout, BDS config, ANR bounds, DVS disablement, etc.
- `imgu_css_cfg_copy()`, `imgu_css_cfg_vmem0()`, and `imgu_css_cfg_dmem0()` fill late-binding ISP parameter memories using firmware memory-offset metadata.
- `imgu_css_cfg_gdc_table()` synthesizes a unity warp table for GDC/DVS.

Dependencies:
- Strongly tied to ABI/firmware structs and offsets from `ipu3-css-fw.h`, `ipu3-css.h`, `ipu3-css-params.h`, and constant tables/defaults from `ipu3-tables.h`.
- Consumes runtime pipe state from `struct imgu_css`/`struct imgu_css_pipe` and writes directly into ABI structs like `imgu_abi_acc_param`, `imgu_abi_osys_config`, and GDC warp params.

Integration role:
- Called by `imgu_css_set_parameters()` in `ipu3-css.c` to populate the current parameter set before it is queued to firmware.
- Central bridge between V4L2/user-facing parameters and firmware-visible binary memory layout.

Risks:
- Very alignment-sensitive; many branches rely on hardware granularity (`IPU3_UAPI_ISP_VEC_ELEMS`, block widths, stripe overlaps, crop limits). Small mistakes can silently corrupt stripe output or hang formatter/scaler hardware.
- Several loops/searches assume firmware/hardware constraints are satisfiable; failures return `-EINVAL`, but debugging why a configuration is rejected will be difficult.
- `imgu_css_cfg_vmem0()` appears to initialize `xnr_vmem` only at index `i = IPU3_UAPI_ISP_TNR3_VMEM_LEN`, not across the full table, which is worth re-checking against the ABI.
- Stripe split logic contains hardware workarounds and asymmetric luma/chroma correction; this is fragile code for refactors.

Study notes:
- Read this as four layers: scaler math, OSYS striping, 3A operation scheduling, then top-level parameter merge/defaulting.
- The most important mental model is that runtime params are not generic structs; they are firmware ABI images whose fields must match exact hardware expectations.
