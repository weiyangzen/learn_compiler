# Research: sources/binutils-gdb/include/vms/eihd.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eihd.h`
- Purpose: main Alpha VMS Extended Image Header definition; this is the top-level table of contents for image metadata.
- Important symbols: `struct vms_eihd` includes offsets to ISD, activation data, symbols/debug data, ident, patch data, extended fixups, and no-optimize psect table; also image type/subtype, privilege mask, header block count, linker flags, symbol vector size, and alias.
- Configuration constants: `EIHD__K_MAJORID/MINORID`, image type codes (`EXE`, `LIM`), subtype codes (`NATIVE`, `CLI`), linker flags `EIHD__M_*`, and selected field offsets (`EIHD__L_*`, `EIHD__Q_*`, `EIHD__C_LENGTH`).
- Integration role: central dispatcher tying together `eisd.h`, `eiha.h`, `eihs.h`, `eihi.h`, `eiaf.h`, and possibly `eihvn.h`.
- Risks/study notes: comment notes that some headers may omit `ext_fixup_off` and following fields, so parsers need version/length-aware bounds checking instead of assuming full struct availability.
