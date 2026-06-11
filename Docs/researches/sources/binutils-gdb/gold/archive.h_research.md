# Research: sources/binutils-gdb/gold/archive.h

Source group: `group-000429-b1fd0734bf00`
Grouped report: `Docs/researches/groups/group-000429-b1fd0734bf00_research.md`

## `sources/binutils-gdb/gold/archive.h`
- Purpose: declares the archive abstraction layer used by `gold` for `.a` files and `--start-lib` groups, plus task wrappers that enqueue archive symbol addition work.
- Important symbols: `Archive_member` carries an `Object*`, preread `Read_symbols_data*`, and argument serial. `Library_base` provides common APIs such as `filename`, `get_mtime`, incremental archive info, unused-symbol visitation, and `Should_include`. `Archive` exposes setup, member counting, member inclusion, thin-archive handling, stats, and file locking/token access. `Lib_group`, `Add_archive_symbols`, and `Add_lib_group_symbols` model start-lib groups and workqueue tasks.
- Dependencies: forward declarations tie this header into most of the linker core: `Task`, `Layout`, `Symbol_table`, `Input_objects`, `Input_group`, `Input_file`, `Mapfile`, and incremental-link metadata. It also depends on `fileread.h` and `workqueue.h` for file/token abstractions.
- Integration role: this header defines the contract between archive parsing/resolution code and the rest of the linker. Other subsystems can treat archives through `Library_base` or schedule them as `Task`s without depending on archive layout details.
- Risks: ownership is manual throughout: raw pointers for `Object`, `Read_symbols_data`, nested archives, blockers, and incremental info. Copying is disabled, but lifetime still relies on task discipline and file locks. `Lib_group::do_filename` returns a heap-allocated `std::string` reference, which is stable but intentionally leaked.
- Study notes: read this alongside `archive.cc`; the header is mostly about data flow and ownership boundaries, while the `.cc` contains the actual extraction policy.
