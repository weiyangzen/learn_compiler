# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_offset.h

Source group: `group-001570-7cfed23a5844`
Grouped report: `Docs/researches/groups/group-001570-7cfed23a5844_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_offset.h`

This header is a pure register-offset map for AMD VPE 6.1.0 hardware. It defines `#define` constants for MMIO register offsets, grouped by `addressBlock` comments, so driver code can program VPE microcontroller, command queues, display-processing blocks, color/scaler stages, output formatting, and perf/debug registers without hardcoding numeric literals.

Important symbols/configuration:
- `regVPEC_*` covers the main VPE decode/control block at commented base `0x46000`: ucode load (`regVPEC_UCODE_ADDR`, `regVPEC_UCODE_DATA`, `regVPEC_UCODE_VERSION`, checksums), global control/power/timestamp/watchdog, status/error/interrupt registers, and queue management.
- `regVPEC_QUEUE0_*` through `regVPEC_QUEUE7_*` define eight nearly identical queue register banks: ring buffer base/rptr/wptr, doorbells, AQL/control, IB/CMDIB base/size/rptr/offset, CSA/context/preempt state. The layout is highly regular and clearly intended for indexed queue setup logic.
- `regVPCNVC_*`, `regVPDSCL_*`, `regVPCM_*`, `regVPDPP_*` describe display-pipeline stages for format conversion, color keying, CSC, scaling, gamma/gamut handling, CRC/debug, and block control.
- `regVPMPCC_*`, `regVPMPC_*`, `regVPFMT_*`, `regVPOPP_*` define blend/composition, output CSC, output gamma/3D LUT/1D LUT, clamp/dither/bit-depth, and output-pipe CRC/clock controls.
- `regVPCDC_*` and `regPERF*` cover front-end/back-end surface/viewport/crossbar/global-sync setup plus perf counter/monitoring registers.
- Every register also has a companion `*_BASE_IDX` macro, but in this file all visible values are `0`, so the meaningful data is the offset constant itself.

Dependencies and integration role:
- The file has no code, types, or includes; it depends entirely on consumer code elsewhere to add the correct block base, perform MMIO reads/writes, and pair these offsets with bitfield/mask definitions.
- The `addressBlock` and `base address` comments are part of the effective contract: consumers must know whether an offset is relative to VPEC (`0x46000`), perfmon (`0x3a708`), or one of the many sub-blocks commented with base `0x0`.
- In practice this is ABI-adjacent hardware-description data: if the offsets are wrong, all higher-level queue scheduling, firmware loading, scaling, and color programming code breaks.

Risks:
- There is no typing or structure, so using the wrong macro against the wrong block or ASIC generation will compile cleanly and fail only at runtime.
- The repeated queue/register patterns invite copy/paste mistakes in consumer code; queue stride appears regular, but this file does not provide indexed abstractions.
- `BASE_IDX` being uniformly `0` here may mislead readers into assuming indexing is irrelevant everywhere; that assumption would have to be validated in other generations/files.
- Because the file is data-heavy and likely generated, drift between this offset header and matching field-definition headers would be hard to spot manually.

Study notes:
- Read this as a hardware map, not logic. The main value is recognizing the block boundaries and repeated programming patterns.
- The most important cluster for command submission is `regVPEC_QUEUE[0-7]_*`; for display pipeline work, focus on `VPCNVC` -> `VPDSCL` -> `VPCM` -> `VPMPCC/VPMPC` -> `VPFMT/VPOPP`.
- Comments identify semantic subsystems better than the flat macro list; the address-block names are the best guide for tracing how later driver code targets each stage.
