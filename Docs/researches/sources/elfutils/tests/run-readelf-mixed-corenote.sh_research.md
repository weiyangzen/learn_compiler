# Research: sources/elfutils/tests/run-readelf-mixed-corenote.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-mixed-corenote.sh`
- Purpose: large architecture matrix for `readelf -n` on core files, covering ARM, s390/s390x, x86_64, AArch64, i686, x32, m68k, and riscv64 note decoding.
- Important mechanics: each fixture asserts exact decoding of note owners/types such as `PRSTATUS`, `PRPSINFO`, `SIGINFO`, `AUXV`, `FILE`, `FPREGSET`, architecture TLS/xstate/high-register/debug-watch notes, and per-arch register naming.
- Dependencies: `test-subr.sh`, many prebuilt core-file fixtures, `readelf`.
- Integration role: this is the main regression shield for note-parser coverage across ABI layouts, endianness/word-size differences, and Linux arch-specific note types.
- Risks: very fixture-specific and broad; a single formatting change in note printing can fail many lines. It verifies rendering, not semantic round-tripping. Coverage is limited to the included core note kinds.
- Study notes: the commented reproduction commands show each core file is intended as a real crash artifact, making this a practical ABI compatibility suite rather than synthetic unit data.
