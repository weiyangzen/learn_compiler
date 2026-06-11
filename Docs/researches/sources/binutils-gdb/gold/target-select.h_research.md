# Research: sources/binutils-gdb/gold/target-select.h

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/target-select.h`
- Purpose: declares the selector framework that decouples target registration/discovery from a centralized hardcoded table.
- `Set_target_once` subclasses `Once` and provides the thread-safe “instantiate exactly once” wrapper around target creation. `Target_selector` holds machine/size/endianness metadata, compatibility names (`bfd_name_`, `emulation_`), the linked-list pointer, and the singleton `Target*`.
- Important extension points: subclasses must implement `do_instantiate_target()` and may override `do_recognize`, `do_recognize_by_bfd_name`, `do_supported_bfd_names`, `do_recognize_by_emulation`, `do_supported_emulations`, and `do_target_bfd_name`. The defaults mostly accept the prefiltered match and instantiate the target.
- Integration role: this is the ABI between per-target backend registration code and the selection logic in `target-select.cc`. It also exposes the public selection helpers (`select_target*`, `supported_*`, `print_output_format`).
- Study notes: the design deliberately avoids a master registry object and instead uses a minimal global-constructor-built pointer list. That keeps each target self-registering with low startup overhead.
- Risks: ownership/lifetime of `instantiated_target_` is not managed here beyond singleton construction; equality for reverse mapping is pointer identity (`is_our_target`), so alternate wrapper objects would break the assumption.
