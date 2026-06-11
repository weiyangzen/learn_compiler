# Research: sources/binutils-gdb/include/opcode/bpf.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/bpf.h`
- Purpose: shared BPF ISA description for binutils, including endian handling, instruction field masks, opcode-class constants, instruction IDs, printable syntax templates, and extractor/matcher APIs.
- Important symbols: `enum bpf_endian`, `bpf_insn_word`, ISA versions `BPF_V1`..`BPF_XBPF`, field masks `BPF_CODE`/`BPF_DST`/`BPF_IMM32`, opcode fragments `BPF_CODE_*`, `BPF_CLASS_*`, `BPF_MODE_*`, `enum bpf_insn_id`, `struct bpf_opcode`, and APIs like `bpf_match_insn`, `bpf_extract_*`.
- Dependencies/configuration: includes `<stdint.h>`. Constants are defined assuming big-endian word layout, and helper code is responsible for handling actual little/big-endian instruction groups.
- Integration role: provides both semantic identity (`bpf_insn_id`) and textual assembly templates (`normal`, `pseudoc`) for each instruction. The template language is central to parsing/printing and includes register-width-aware placeholders and explicit signed-offset rules.
- Risks: endianness is easy to mishandle because the constants are always expressed in big-endian form even when matching little-endian instructions. `lddw` being 128-bit is another special case that affects table matching and immediate extraction.
- Study notes: the most useful split is “encoding constants” vs “table schema.” The comments on `%o16`, `%I32`, and repeated register placeholders explain parsing behavior that would otherwise be easy to misimplement.
