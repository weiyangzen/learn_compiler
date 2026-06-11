# Research: sources/binutils-gdb/include/vms/eiaf.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eiaf.h`
- Purpose: describes the fixed header of the Extended Image Activator Fixup section in Alpha VMS images.
- Important symbols: `struct vms_eiaf` is a table of offsets and counts for relocation/fixup substreams: `qrelfixoff`, `ldotadroff`, `codeadroff`, `lpfixoff`, `chgprtoff`, `shlstoff`, `lppsbfixoff`, plus counts like `shrimgcnt`.
- Integration role: this is a directory record for later fixup payloads rather than the payloads themselves; loaders/linkers use it to locate subordinate sections.
- Dependencies: no C-level dependencies besides standard integer storage; semantic dependencies are other VMS records such as shareable image lists and protection-change entries.
- Risks/study notes: mixed 4-byte and 8-byte raw fields mean readers must distinguish RVAs/offsets/links carefully; typoed comments (`quardword`) indicate comments are not a reliable specification source.
