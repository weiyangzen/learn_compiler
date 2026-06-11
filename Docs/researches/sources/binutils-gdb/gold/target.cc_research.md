# Research: sources/binutils-gdb/gold/target.cc

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/target.cc`
- Purpose: default target behavior shared by backend implementations. It covers object instantiation by ELF header type, default output-section creation, local-label classification, split-stack defaults, code fill/NOP writing, PLT FDE defaults, and ELF-header OSABI adjustment for sized targets.
- Important functions: `Target::do_is_local_label_name` implements the default discard-locals heuristic (`.L`, `..`, and `_.L_` patterns). `do_make_elf_object_implementation<size,big_endian>` selects `Sized_relobj_file` for `ET_REL` or `ET_EXEC` with `--just-symbols`, and `Sized_dynobj` for `ET_DYN`.
- Output/layout helpers: `do_make_output_section` constructs a plain `Output_section`; `match_view` and `set_view_to_nop` provide generic code-patching utilities, with optional target-specific code fill; `do_plt_fde_location` defaults `.eh_frame` PLT FDEs to the PLT’s address and size.
- Split-stack behavior is intentionally conservative. `do_is_call_to_non_split` defaults to “functions only,” while `do_calls_non_split` emits a one-time error because generic gold lacks split-stack conversion support unless a target overrides it.
- `Sized_target<size,big_endian>::do_adjust_elf_header` is the main ABI-tuning hook shown here: it rewrites `EI_OSABI` in the output ELF header when the target requests a non-default OSABI.
- Integration role: depends on `dynobj.h`, `symtab.h`, `output.h`, and `target.h`. This is base-class infrastructure that concrete targets inherit and selectively override.
- Risks/study notes: target correctness depends on overriding the right defaults. Generic behaviors here are intentionally minimal; a backend that forgets to override split-stack, relocation-adjacent code fill, or object recognition quirks can compile but still produce incorrect or limited behavior.
