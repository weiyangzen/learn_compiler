# Research: sources/bpf-next/drivers/acpi/apei/erst.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/erst.c`
- Purpose: full ERST implementation for firmware-backed persistent error storage, plus pstore integration for CPER-encoded crash records.
- Important symbols/configuration: `erst_disable`, `erst_erange`, raw-spinlock `erst_lock`, interpreter op table `erst_ins_type[]`, storage operations `__erst_write_to_storage()`, `__erst_read_from_storage()`, `__erst_clear_from_storage()`, public APIs `erst_write()`, `erst_read()`, `erst_read_record()`, `erst_clear()`, and pstore hooks in `erst_info`.
- Dependencies: ACPI ERST tables, APEI executor/resource helpers, CPER structures, pstore, raw spinlocks for NMI/firmware exclusion, vmalloc/kvfree for record-id cache growth.
- Integration role: owns the error log address range mapping, exposes generic ERST services to other kernel code, and optionally registers a pstore backend that stores dmesg/MCE data in CPER-wrapped ERST records.
- Risks: NVRAM mode is stubbed out with `-ENOSYS`; table- and firmware-driven execution can fail late; many paths run under raw spinlock because the ERST range is shared state, so sleepable operations are carefully avoided there.
- Study notes: the record-id cache is a key design piece. Iteration APIs decouple firmware enumeration from consumers, support concurrent readers via refcounting, and compact invalidated IDs only when no iterator is active.
