# Research: sources/binutils-gdb/gold/fileread.h

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/fileread.h`
- Purpose: declarations for gold’s file-reading subsystem: timestamp abstraction, `File_read`, persistent `File_view`, and `Input_file`.
- Important symbols/configuration: `Timespec` normalizes host `stat` timestamp differences; `File_read::page_size = 8192`, `max_readv_entries = 128`; `Clear_views_mode` controls cache eviction behavior.
- Key API surface: `File_read::get_view/read/get_lasting_view/read_multiple/release/descriptor/get_mtime`; static stats/dependency helpers; `Input_file::open/find_file/try_extra_search_path/will_search_for`.
- Dependencies: `token.h` for `Task_token`, plus forward declarations for `Task`, `Dirsearch`, `Input_file_argument`, `Position_dependent_options`.
- Integration role: defines the ownership and locking contract used throughout gold when tasks read input bytes and when archive/object lifetimes span multiple task phases.
- Risks: `View::Data_ownership` comment says allocated data should use `delete[]`, but implementation in `.cc` uses `free`; current code is internally consistent because allocation uses `malloc`, but the comment is misleading and easy to misuse.
- Study notes: `whole_file_view_` is special-cased throughout the implementation and can be permanent (`DATA_NOT_OWNED`) for test/in-memory inputs.
