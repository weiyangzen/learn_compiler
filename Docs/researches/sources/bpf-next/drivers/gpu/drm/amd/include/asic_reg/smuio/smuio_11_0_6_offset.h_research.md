# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_offset.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_offset.h`
- Purpose: minimal register-offset header for SMUIO 11.0.6.
- Important symbols/configuration: only three offsets are exposed under base address `0x5a000`: `mmCGTT_ROM_CLK_CTRL0` (`0x00e4`), `mmROM_INDEX` (`0x00e5`), and `mmROM_DATA` (`0x00e6`), all with `BASE_IDX 0`.
- Dependencies: intended to be used with a matching 11.0.6 mask header; the naming convention (`mm*`) differs from later `reg*` headers.
- Integration role: this subset is enough for ROM clock gating and indexed ROM read/write access, suggesting the visible consumer scope is limited to ROM interaction rather than full SMUIO programming.
- Risks: the header is intentionally sparse. Code assuming a complete SMUIO map would fail at compile time or fall back to wrong versioned constants. The `BASE_IDX` value is part of the addressing contract and must not be mixed with headers using another index space.
- Study notes: compare with 13.0.2 to see the same ROM region expanded into a much larger block; 11.0.6 here is a narrow cutout, not a full IP description.
