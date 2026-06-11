# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_offset.h

Source group: `group-001455-f2765381a886`
Grouped report: `Docs/researches/groups/group-001455-f2765381a886_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_offset.h`

Purpose: auto-style register map header for AMD `athub` IP block version `2.0.0`. It exposes symbolic MMIO offsets and companion `*_BASE_IDX` macros for three address blocks, with the comments documenting block base addresses: `athub_atsdec` at `0x3000`, `athub_xpbdec` at `0x3190`, and `athub_rpbdec` at `0x3350`.

Important symbols/configuration: `mmATC_*` covers ATS control/status/fault reporting, default page handling, VMID/PASID mappings (`mmATC_VMID0_PASID_MAPPING` through `mmATC_VMID31_PASID_MAPPING`), ATS status snapshots, and perf counters. `mmATHUB_*` covers misc control, PCIe ATS/PASID/page-request control, per-VF ATS control registers (`mmATHUB_PCIE_ATS_CNTL_VF_0` through `_VF_30`), interrupt credit, virtualization reset, and active-function tracking. `mmXPB_*` covers router source/destination maps, XDMA routing, CLG/match/mask/unit-ID mapping tables, P2P BAR/peer BAR windows, interface/pipe status, clock gating, and sticky status bits. `mmRPB_*` covers pass/block/tag config, arbitration, BIF and queue controls, read/write switching/combining, ATS, SDP port controls, and another perf-counter bank. The include guard is `_athub_2_0_0_OFFSET_HEADER`.

Dependencies: this file is pure preprocessor data; it has no C types or functions. It depends on consumers elsewhere in the AMDGPU driver stack to combine these offsets with the documented block base and to use matching field-definition headers for bit layouts. `*_BASE_IDX` is uniformly `0` here, suggesting a shared register-access API expects both an offset and a base selector.

Integration role: this is part of the hardware ABI surface inside the driver. These constants are the canonical link between source code and the ATHUB register file for ATS, PCIe address translation, VMID/PASID virtualization, XPB routing, and RPB queue/arbitration control. Any low-level register read/write path, tracing tool, or firmware/driver coordination that touches ATHUB needs these exact values.

Risks: the file contains raw numeric contracts with little semantic documentation, so misuse is easy if a caller picks the wrong block or assumes contiguity where gaps exist. Off-by-one mistakes are plausible in the repeated VMID and VF ranges. The block base addresses are only comments, not encoded in macros, so callers must know how offsets are anchored. Because there are no field masks here, writing a register from this file alone risks corrupting unrelated bits.

Study notes: treat this as an offset catalog, not a behavioral spec. Read it alongside bitfield/mask headers and call sites that program ATS, PASID, SR-IOV VF state, XPB routing, or RPB arbitration. The sparse holes in numbering such as the jump from `0x005f` to `0x0061` likely indicate reserved or omitted registers, which matters when comparing against hardware docs or generated tables.
