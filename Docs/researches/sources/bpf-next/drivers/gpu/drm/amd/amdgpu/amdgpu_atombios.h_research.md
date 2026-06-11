# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.h

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.h`
- Purpose: public header for ATOMBIOS helpers and parsed data structures used by the rest of AMDGPU.
- Important symbols: `struct atom_clock_dividers` and `struct atom_mpll_param` encode PLL results with endian-sensitive bitfields; `struct atom_mc_reg_table` models MC timing/register programming tables; `struct atom_voltage_table` models GPIO voltage lookup tables.
- Dependencies/integration: prototypes connect BIOS parsing to display bring-up, clock programming, spread spectrum, voltage queries, scratch register handling, sysfs init, and generic data-table access.
- Risks: bitfield layout depends on `__BIG_ENDIAN`; users must treat `fb_div`/subfields carefully. There is a duplicated prototype for `amdgpu_atombios_get_clock_dividers`, harmless to C but a maintenance smell.
- Study notes: many declarations are gated by `CONFIG_DRM_AMDGPU_SI`, so SI-era voltage/MC helpers are optional build-time features rather than unconditional ABI.
