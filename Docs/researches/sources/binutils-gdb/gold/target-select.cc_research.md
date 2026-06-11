# Research: sources/binutils-gdb/gold/target-select.cc

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/target-select.cc`
- Purpose: runtime target selection and output-format reporting. It walks a global linked list of registered `Target_selector` objects to find the linker backend matching an input ELF file, a BFD name, or a GNU emulation name.
- Important symbols: file-scope `target_selectors` is the head of the registration list. `Target_selector::Target_selector` prepends itself during static initialization. `Set_target_once::do_run_once`, `Target_selector::instantiate_target`, and `set_target` ensure each selector constructs at most one backend instance.
- Selection APIs: `select_target` matches machine, word size, and endianness first, then delegates finer recognition to the selector. `select_target_by_bfd_name` and `select_target_by_emulation` support `--oformat` and `-m`. `supported_target_names` and `supported_emulation_names` enumerate help text.
- `print_output_format` is the user-facing utility path. If no target has been fixed yet, it either trusts a user-provided `--oformat` after validation or forces target initialization through `parameters_force_valid_target()`, then reverse-maps the instantiated `Target*` back to a BFD name.
- Integration role: depends on `parameters`, `options`, `elfcpp`, and the `Target_selector` abstraction from `target-select.h`. It is startup/CLI glue rather than relocation or symbol logic.
- Risks: global constructor registration order is simple but inherently static-init-based; selector matching is linear over the registered list; reverse mapping for `print_output_format` assumes each instantiated target corresponds cleanly to one selector/BFD name.
