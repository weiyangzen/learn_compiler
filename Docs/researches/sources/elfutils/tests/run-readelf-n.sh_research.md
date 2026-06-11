# Research: sources/elfutils/tests/run-readelf-n.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-n.sh`
- Purpose: regression suite for `readelf -n` on note sections/segments, GNU property notes, GNU build attributes, ABI tags, build IDs, and custom property-note padding/layout across 32/64-bit LE/BE objects plus AArch64 properties.
- Important mechanics: covers section-vs-segment note walking, owner/type collision handling (`VERSION` vs GNU ABI tag semantics), `.gnu.build.attributes` rendering, and hand-written `.note.gnu.property` assembly validating padding/alignment rules and property decoding.
- Dependencies: `test-subr.sh`, many prebuilt note/property fixtures, `readelf`; comments include source snippets and assembler recipe for synthetic property notes.
- Integration role: this is the central note/property parser test outside core files, especially for GNU property ABI details that affect loaders, hardening, and architecture feature bits.
- Risks: some assertions depend on exact build IDs and producer-generated property payloads; the hand-authored GNU property tests are strong for format correctness but still cover only a few property IDs.
- Study notes: the paired 32/64-bit LE/BE object tests are specifically about note payload alignment rules, not just property pretty-printing.
