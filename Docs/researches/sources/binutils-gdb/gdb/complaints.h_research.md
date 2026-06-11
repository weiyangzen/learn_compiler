# Research: sources/binutils-gdb/gdb/complaints.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/complaints.h`
- Purpose: public complaint API and interceptor declarations.
- Important symbols: `complaint_internal`, `stop_whining`, inline `have_complaint`, macro `complaint(FMT, ...)`, `clear_complaints`, `complaint_collection`, `complaint_interceptor`, and `re_emit_complaints`.
- API shape: the macro avoids expensive formatting/gettext work when complaints are disabled; `complaint_interceptor` subclasses the warning-hook handler and exposes `release()` for collected messages.
- Integration role: used by symbol-reading code that wants rate-limited, optionally thread-collected complaints.
- Study notes: macro-based guard is significant for hot paths; collected complaints are stored as unique strings, so duplicates collapse during interception.
