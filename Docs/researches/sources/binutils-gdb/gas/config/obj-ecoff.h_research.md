# Research: sources/binutils-gdb/gas/config/obj-ecoff.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-ecoff.h`
- Purpose: ECOFF configuration header binding generic GAS object hooks to ECOFF implementations and defining per-symbol object storage.
- Important symbols/configuration: `OBJ_ECOFF`, `ECOFF_DEBUGGING`, `struct ecoff_sy_obj`, hook macros `obj_frob_symbol`, `obj_frob_file_before_fix`, `obj_frob_file`, `obj_app_file`, `OBJ_PROCESS_STAB`.
- Dependencies: includes `ecoff.h`, `targ-cpu.h`; relies on ECOFF generic functions declared elsewhere.
- Integration role: enables GAS to treat ECOFF as an object backend while reusing generic ECOFF debugging infrastructure.
- Risks/study notes: very thin wrapper, but it changes behavior materially by routing stabs and file switches into ECOFF rather than generic ELF/COFF paths.
