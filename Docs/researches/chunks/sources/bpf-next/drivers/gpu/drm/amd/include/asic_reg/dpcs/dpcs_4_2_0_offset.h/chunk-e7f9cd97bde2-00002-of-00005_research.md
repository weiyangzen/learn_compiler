## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a register-offset header for AMD DPCS 4.2.0 hardware blocks. It contains only preprocessor constants mapping symbolic register names to hexadecimal indirect-register offsets, with no functions, structs, includes, or logic visible in this partial view.

Important symbols are the many `ixDPCSSYS_*` macros. The visible portion finishes part of the `CR0` block, then starts `// addressBlock: dpcssys_cr1_rdpcstxcrind` with `// base address: 0x0`. Major visible groups include `CR0_RAWAONLANE0..3`, `CR0_RAWAONLANEX`, `CR0_SUPX`, `CR0_LANEX`, `CR0_RAWMEM`, `CR0_RAWLANEX`, then `CR1_SUP`, `CR1_LANE0..3`, `CR1_RAWCMN`, `CR1_RAWLANE0..3`, and `CR1_RAWAONLANE0..2` before the chunk cuts off. Lane-local register groups use regular stride patterns, commonly `0x100` per lane, for example `CR1_RAWLANE0` at `0x3000`, `RAWLANE1` at `0x3100`, and so on.

The constants cover display PHY/link control areas: MPLL and SSC configuration, reference clocks, power timing, TX/RX override paths, RX CDR/DPLL/VCO calibration, adaptation and DFE status, PCS/PMA bridge registers, IRQ status/clear/mask registers, firmware/config/status IDs, analog TX/RX controls, RTUNE, DCC, OCLA, and raw memory/ROM/RAM windows.

Dependencies are purely C preprocessor-level: consumers include this header and use the macro names as numeric offsets. No bit masks or field definitions are visible here, so bit-level access likely depends on companion mask/shift headers or caller-side constants not shown in this chunk.

Integration role is ABI/binary-tooling relevant because these numeric offsets are the contract between driver code and hardware register space. Any consumer using AMDGPU DRM DPCS register access needs these exact values to read, write, poll, or dump the intended hardware registers.

Risks: the file appears generated or hardware-spec-derived, so manual edits are high risk. Duplicate-looking lane templates must preserve exact per-lane offsets. Missing or shifted constants can silently target the wrong hardware register. This chunk is partial, starting mid-definition context and ending mid-macro, so include guards, generation metadata, earlier `CR0` registers, and later `CR1` entries are unavailable for review.

Study notes: read macro names by hierarchy: `DPCSSYS` block, `CR0`/`CR1` instance, sub-block such as `SUP`, `LANE`, `RAWLANE`, `RAWAONLANE`, then functional area and register name. The `X` variants such as `LANEX` and `RAWLANEX` appear to define generic lane-address templates separate from numbered lane instances.
