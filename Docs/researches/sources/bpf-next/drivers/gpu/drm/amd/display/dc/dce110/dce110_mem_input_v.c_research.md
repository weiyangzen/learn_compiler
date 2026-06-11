# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_mem_input_v.c`
- Purpose: DCE11 underlay/UNP memory-input implementation that programs surface addresses, tiling, size/rotation, pixel format, page-table behavior, arbitration/watermarks, and flip state for video/underlay planes.
- Important symbols: `set_flip_control`, `program_pri_addr_l/c`, `program_tiling`, `program_size_and_rotation`, `program_pixel_format`, `dce_mem_input_v_program_pte_vm`, `dce_mem_input_v_program_display_marks`, `dce110_allocate_mem_input_v`, and the `dce110_mem_input_v_funcs` vtable.
- Dependencies: raw MMIO helpers from `dm_services.h`; DCE11 and GMC 8.2 register/mask headers; DAL types like `dc_plane_address`, `dc_tiling_info`, `plane_size`, `dce_watermarks`, `mem_input`, and `dce_mem_input`.
- Integration role: fills `mem_input_funcs` for the underlay path via `dce110_mem_input_v_construct`; higher layers call this through the generic `mem_input` interface rather than directly.
- Risks: many hard-coded register values (`0xff` request limits, `0x4000800` arbitration); unsupported address types hit `BREAK_TO_DEBUGGER`; `flip_immediate`, `dcc`, `horizotal_mirror`, and `stutter_enter` are ignored; PTE settings derive from coarse static tables and default fallbacks.
- Study notes: luma/chroma are programmed separately; video formats only special-case 4:2:0 in `UNP_GRPH_CONTROL_EXP`; “pending” flip completion is inferred from `UNP_GRPH_UPDATE` and only then copies `request_address` into `current_address`.
