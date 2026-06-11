# Research: sources/bpf-next/drivers/misc/lkdtm/perms.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/perms.c`
- Purpose: tests kernel memory permission hardening: write-protection (`.rodata`, `__ro_after_init`, kernel text), execute-never on data/stack/kmalloc/vmalloc/userspace/NULL, and forbidden userspace access from kernel.
- Important symbols/config: static targets `data_area`, `rodata`, `ro_after_init`, runtime-initialized `do_nothing_ptr`; helpers `execute_location()`, `execute_user_location()`, `setup_function_descriptor()`; category `perms_crashtypes`.
- Dependencies: MM APIs (`vm_mmap`, `vm_munmap`), cache flush, objtool CFI annotations, function descriptor helpers on relevant archs, and usercopy helpers.
- Integration role: permission-focused LKDTM crashtypes; `lkdtm_perms_init()` seeds `do_nothing_ptr` and proves `__ro_after_init` was writable during init.
- Risks: highly architecture-dependent behavior around function descriptors, executable mappings, and CFI; `WRITE_OPD` is only meaningful on platforms with function descriptors; tests intentionally violate memory permissions and may hard-fault immediately.
- Study notes: `EXEC_RODATA` calls `lkdtm_rodata_do_nothing` from the separate `rodata.c` object so objcopy/link placement can keep it in a non-executable read-only region.
