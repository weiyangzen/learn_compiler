# Research: sources/bcc/src/cc/usdt/CMakeLists.txt

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/usdt/CMakeLists.txt`
- Purpose: builds `usdt-static` from `usdt_args.cc` and `usdt.cc`.
- Important symbols/config: `add_library(usdt-static STATIC ...)`.
- Dependencies/config: no extra flags shown here; this is a narrow build unit declaration.
- Integration role: isolates USDT support as a static library consumed elsewhere.
- Risks/study notes: any additional USDT source must be added manually here.
