## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is a generated-style AMD MMHUB 9.4.1 register offset header. It exposes C preprocessor constants mapping symbolic MMIO register names to register offsets, plus matching `*_BASE_IDX` constants used to select the register base aperture. The file content shown is data-only: no functions, structs, includes, guards, or bitfield definitions are visible in this chunk.

Important visible register groups:

- `mmMMEA2_*`, `mmMMEA3_*`, `mmMMEA4_*`: memory-management/effective-address decoder blocks. These define DRAM, GMI, IO, SDP, address normalization, address decode, hashing, EDC, DSM, perf counter, and clock-control registers.
- Address block comments document hardware block groupings and base addresses, e.g. `mmhub_ea_mmeadec3` at `0x69900`, `mmhub_ea_mmeadec4` at `0x69e00`.
- `mmPCTL0_*`: power/control and deep-sleep related registers for MMHUB slices and UTCL2, including save/restore ranges and RENG RAM index/data controls.
- `mmVML1_0_*`, `mmVML1PL0_*`, `mmVML1PR0_*`: L1 TLB status and performance counter registers.
- `mmATCL2_0_*`: ATC L2 control/status/cache/power/clock registers.
- `mmVML2PF0_*`, `mmVML2VC0_*`: VM L2 control, protection fault handling, context controls, invalidation engines, and page table base/start/end address registers.
- `mmVMSHAREDPF0_*`, `mmVMSHAREDVC0_*`, `mmVMSHAREDHV0_*`: shared VM, framebuffer aperture, PCI/IOMMU/ATS, virtualization, MARC, and GPUIOV-related registers.
- `mmATCL2PFCNTR0_*`, `mmATCL2PFCNTL0_*`, `mmVML2PL0_*`, `mmVML2PR0_*`: performance counter result/configuration registers.
- `mmDAGB5_*` and start of `mmDAGB6_*`: DAGB read/write client, credit, pending, VC, clock, FIFO, and perf counter registers.

Dependencies are implicit through macro use: this header provides constants for code that performs AMDGPU MMIO register reads/writes or register table construction. The visible chunk itself has no compile-time dependencies except the C preprocessor. Every register has a paired `*_BASE_IDX`, usually `1`; two visible aliases, `mmMC_VM_XGMI_LFB_CNTL` and `mmMC_VM_XGMI_LFB_SIZE`, use `BASE_IDX 0`.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code can refer to symbolic names instead of raw offsets, while tooling can map hardware register names to offsets for dumps, diagnostics, firmware interaction, or register programming sequences.

Risks and gotchas:

- This chunk begins and ends mid-file; surrounding guards, earlier blocks, and the full `mmDAGB6_*` set are not visible.
- Register offsets are dense and repetitive; manual edits are high risk. A wrong hex value or mismatched `*_BASE_IDX` can target the wrong hardware register.
- Some offset numbers are reused across differently based register spaces. For example, `mmMC_VM_XGMI_LFB_CNTL` is `0x0823` with `BASE_IDX 0`, while nearby `mmMMEA4_ADDRDEC2_ADDR_SEL2_CS01` also uses `0x0823` with `BASE_IDX 1`.
- No bit masks, shifts, reset values, or access permissions are present here, so this file only answers “where is the register,” not “how to program it.”

Study notes: treat the naming pattern as the primary structure. Prefixes identify block instances (`MMEA3`, `PCTL0`, `VML2VC0`, `DAGB5`), suffixes identify register purpose, and `addressBlock` comments give the hardware grouping and base address context. For actual behavior, this offset header must be paired with corresponding mask/shift headers or driver call sites.
