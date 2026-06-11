# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_init.c

Source group: `group-001430-beb7b74d5f37`
Grouped report: `Docs/researches/groups/group-001430-beb7b74d5f37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn401/dcn401_init.c`
- Purpose: wires DCN4.01 function tables into the generic display core by populating `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`.
- Important symbols/configuration: `dcn401_funcs`, `dcn401_private_funcs`, `dcn401_hw_sequencer_init_functions`. The tables mix DCN4.01 implementations with reused code from `dce110`, `dcn10`, `dcn20`, `dcn21`, `dcn30`, `dcn31`, `dcn32`, and `dcn35`.
- Dependencies: depends on many generation headers because DCN4.01 selectively inherits older helpers. Examples visible here: front-end/context application from older generations, DCN4.01-specific sequencing and bandwidth logic, DCN3.2 phantom/MALL helpers, and DCE-era link/backlight/power primitives.
- Integration role: this file defines the actual behavior surface the rest of the driver calls. It shows which operations are generation overrides versus inherited defaults. Notably, DCN4.01 opts into sequence-based variants for plane disconnect/power-down, pipe programming, MPCC wait, ODM update, MALL programming, and HW-lock/recovery paths.
- Risks: function table composition is easy to break because semantics come from multiple generations. A wrong assignment here silently changes runtime behavior even when implementation files are correct.
- Study notes: this is the fastest map for understanding “what is new in DCN4.01.” Compare entries bound to `dcn401_*` against reused legacy functions.
