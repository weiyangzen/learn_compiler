## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GFX9 register field mask/shift header. It exposes preprocessor constants for bitfield extraction and construction in GPU MMIO register programming. The visible section is entirely `#define` data: no functions, structs, includes, or executable logic.

Important symbol families:

- `CGTS_CU*_..._CTRL_REG`: per-compute-unit clock/power gating control fields for CUs 8 through 15, plus later `TCPI` controls for CUs 0 through 15.
- Repeated fields include unit activity values and overrides: `SP00`, `SP01`, `SP10`, `SP11`, `LDS`, `SQ`, `TA`, `SQC`, `TD`, `TCPF`, `TCPI`, with paired `__SHIFT` and `_MASK` macros.
- `CGTT_*_CLK_CTRL`: clock gating controls for graphics blocks such as `SPI`, `PC`, `BCI`, `VGT`, `IA`, `WD`, `PA`, `SC`, `SQ`, `SQG`, `SX`, `TD`, `TA`, `TCPI`, `TCI`, `GDS`, `DB`, `CB`, `TCC`, `TCA`, `CP`, `CPF`, `CPC`, `RLC`, `RMI`, and `TCPF`.
- Common `CGTT` layout: low bits define `ON_DELAY` and `OFF_HYSTERESIS`; high bits define soft stall, soft override, core override, debug/perf enable, or register override controls.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: force-CU-on masks split by shader hardware halves: `FORCE_CU_ON_SH0` in bits 0-15 and `FORCE_CU_ON_SH1` in bits 16-31.
- `SQ_POWER_THROTTLE` and `SQ_POWER_THROTTLE2`: fields for min/max power, phase offset, max power delta, interval sizing, ratio, and reference clock selection.
- Address block markers visible as comments: `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, and `gc_hypdec`.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: SR-IOV-style virtual function framebuffer size/offset fields, each split into low 16-bit size and high 16-bit offset.
- `VM_IOMMU_*`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_*`: IOMMU, MARC, and PCIe ATS enable/control masks.
- `CP_HYP_*`, `CP_PFP_*`, `CP_ME_*`: command processor microcode address/data and RAM access field definitions. The chunk ends mid-symbol at `CP_CE_UCODE_ADDR__`.

Dependencies are implicit: C/C++ kernel code can include this header and combine these masks with register addresses from companion ASIC register headers. The macros use `L`-suffixed integer literals, so users should be mindful of signedness and width when shifting, masking, or assigning to narrower types.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware register layouts. Driver code that powers, clocks, virtualizes, or uploads firmware to GFX9 GPU blocks depends on these exact bit positions matching silicon documentation.

Risks:

- This chunk begins and ends mid-file; surrounding include guards, register address definitions, and later `CP_CE_UCODE_ADDR` fields are not visible.
- Repetitive generated macros are easy to mistype if edited manually; a single mask/shift mismatch would silently program the wrong hardware bit.
- Reserved/spare fields such as `RESERVED`, `SPARE`, and high-bit override fields should not be written casually.
- Some fields use full-width masks like `0xFFFFFFFFL`; callers need unsigned-safe handling to avoid sign-extension surprises on unusual build contexts.

Study notes: treat each macro name as `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`. To set a field, clear with `_MASK`, then OR in `(value << __SHIFT) & _MASK`. Repeated CU/VF patterns are useful for recognizing array-like hardware instances, but this header itself provides no iteration helpers or semantic validation.
