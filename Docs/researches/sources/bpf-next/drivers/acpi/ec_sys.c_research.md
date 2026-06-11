# Research: sources/bpf-next/drivers/acpi/ec_sys.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/ec_sys.c`
- Purpose: debugfs-facing EC access shim exposing raw EC state and I/O to userspace for diagnostics.
- Important symbols/config: `write_support` module param gates dangerous writes; `EC_SPACE_SIZE` fixes exposed address space to 256 bytes; file ops are `acpi_ec_read_io` / `acpi_ec_write_io`.
- Dependencies: uses exported `ec_read()` / `ec_write()` from `ec.c`, debugfs, and the global `first_ec`.
- Integration role: creates `/sys/kernel/debug/ec/ec0/` entries (`gpe`, `use_global_lock`, `io`) when an EC exists at module init.
- Risks: write path can corrupt firmware-managed controller state; debugfs metadata currently uses `first_ec` rather than the `ec` argument, so the code is effectively single-EC aware despite the directory naming.
- Study notes: this is a thin facade, not a second EC implementation; behavior depends entirely on `ec.c` transaction semantics.
