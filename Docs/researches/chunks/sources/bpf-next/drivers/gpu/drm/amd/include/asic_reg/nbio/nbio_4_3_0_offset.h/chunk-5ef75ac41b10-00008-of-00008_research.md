## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

Partial view of an AMDGPU NBIO 4.3.0 ASIC register-offset header. This chunk defines preprocessor constants for PCIe configuration-space offsets under `cfgBIF_CFG_DEV0_EPF3_1_*`, apparently for device 0, endpoint/function path `EPF3_1`.

Important symbols are `#define` register names mapped to hexadecimal offsets, including PCIe power budgeting registers, Dynamic Power Allocation registers, ACS, PASID, and ARI capability/control registers. Examples include `PCIE_PWR_BUDGET_DATA_SELECT` at `0x0244`, `PCIE_DPA_CAP` at `0x0254`, `PCIE_ACS_CNTL` at `0x02a6`, `PCIE_PASID_CNTL` at `0x02d6`, and `PCIE_ARI_CNTL` at `0x032e`.

Dependencies are purely preprocessor-level: consumers include this header to access symbolic register offsets. The visible chunk has no functions, structs, includes, or runtime logic. Integration role is ABI/binary-tooling relevant because these constants encode hardware register layout; driver code using them depends on exact numeric values.

Risks are mostly correctness and generation drift. A wrong offset could make the driver read or write the wrong PCIe capability/control field. Several offsets are byte-granular and not all are 32-bit aligned, such as `0x025e`, `0x0261`, and `0x02a6`, so consumers must use access widths appropriate to the underlying register. The chunk begins mid-definition with a bare `0x0230`, indicating this is only the tail of a much larger generated-style header; nearby context is unavailable.

Study notes: treat these macros as data, not behavior. When tracing usage, search for the full macro prefix `cfgBIF_CFG_DEV0_EPF3_1_` and verify whether accessors expect byte offsets, dword offsets, or PCI config-space offsets. The final `#endif` closes a header guard or conditional region defined outside the visible chunk.
