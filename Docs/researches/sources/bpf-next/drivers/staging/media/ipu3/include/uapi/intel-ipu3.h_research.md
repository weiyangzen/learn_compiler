# Research: sources/bpf-next/drivers/staging/media/ipu3/include/uapi/intel-ipu3.h

Source group: `group-003335-a5724b2b0bb0`
Grouped report: `Docs/researches/groups/group-003335-a5724b2b0bb0_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/include/uapi/intel-ipu3.h`
Purpose: public userspace ABI for Intel IPU3 metadata buffers and per-frame/per-pipeline tuning. This is the contract behind `V4L2_META_FMT_IPU3_PARAMS` and `V4L2_META_FMT_IPU3_STAT_3A`.

- Important symbols: format IDs `V4L2_META_FMT_IPU3_PARAMS` and `V4L2_META_FMT_IPU3_STAT_3A`; control IDs `V4L2_CID_INTEL_IPU3_BASE` and `...MODE`; top-level payloads `struct ipu3_uapi_stats_3a`, `struct ipu3_uapi_acc_param`, and `struct ipu3_uapi_params`.
- Structure of the ABI: the first half is 3A statistics/config (`AWB`, `AE`, `AF`, `AWB_FR`, bubble info, fixed-function enable state); the second half is accelerator/ISP tuning for major image-processing blocks (`BNR`, demosaic, CCM, gamma, CSC, shading, IEFD, CHNR, TCC, ANR, linearization, TNR3, XNR3, obgrid).
- Layout discipline is central: almost every hardware-facing struct is `__packed`, with many members `__attribute__((aligned(32)))`; many fields are bitfields with hardware-width comments. Buffer-size macros such as `IPU3_UAPI_AWB_MAX_BUFFER_SIZE`, `IPU3_UAPI_AF_Y_TABLE_MAX_SIZE`, and LUT sizes are ABI-defining constants, not convenience helpers.
- Dependencies: only `<linux/types.h>` is included here, but the header also assumes V4L2 macro definitions (`v4l2_fourcc`, `V4L2_CID_USER_BASE`) are visible from the include context.
- Integration role: driver/userspace exchange this exact binary layout through V4L2 metadata queues. `struct ipu3_uapi_flags` lets userspace send sparse updates, while `struct ipu3_uapi_params` bundles all possible accelerator, VMEM, DMEM, and obgrid inputs into one metadata payload.
- Risks: bitfield packing and signedness are architecture/compiler sensitive, so compatibility depends on kernel/userspace sharing the same UAPI definition exactly. Several comments note hardware/firmware limitations, e.g. AE output may be ignored and consumers may need AWB RGB tables instead. Range comments are documentation only here; validation must happen elsewhere.
