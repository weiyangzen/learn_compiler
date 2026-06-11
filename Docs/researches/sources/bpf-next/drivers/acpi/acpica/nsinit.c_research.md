# Research: sources/bpf-next/drivers/acpi/acpica/nsinit.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsinit.c`
- Purpose: post-load namespace initialization for deferred objects, device `_INI/_STA` processing, and OpRegion `_REG` execution.
- Important symbols: `acpi_ns_initialize_objects`, `acpi_ns_initialize_devices`, `acpi_ns_init_one_package`; static walkers `acpi_ns_init_one_object`, `acpi_ns_find_ini_methods`, `acpi_ns_init_one_device`.
- Dependencies: namespace walks, interpreter lock, package/bank-field argument resolution, `acpi_ev_initialize_op_regions`, `_STA` helper `acpi_ut_execute_STA`, object evaluation.
- Integration role: completes runtime setup after namespace load and before normal device-driver use.
- Risks: object initializer ignores per-object failures to avoid aborting the walk; device init behavior depends on `_STA` semantics and subtree flagging; `_OSI` outcome later toggles `acpi_gbl_truncate_io_addresses`.
- Study notes: it first marks subtrees containing `_INI` to prune later walks; root `_INI` and `\_SB._INI` get explicit early execution; only package and bank-field init remain deferred here.
