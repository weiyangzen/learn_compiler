# Research: sources/bcc/examples/cgroupid/Makefile

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cgroupid/Makefile`
- Purpose: standalone build recipe for the `cgroupid` utility.
- Important symbols/deps: `gcc -Wall -static -o cgroupid cgroupid.c`.
- Integration/risk/study: deliberately outside CMake; static linking improves portability but may fail on systems lacking static libc pieces.
