# Research: sources/bpf-next/include/linux/net/intel/libie/adminq.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/libie/adminq.h`
- Purpose: firmware Admin Queue protocol definitions for Intel Ethernet “libie” code, including descriptors, command payloads, capability records, error codes, and logging opcodes.
- Important symbols: `LIBIE_CHECK_STRUCT_LEN`, `LIBIE_AQ_MAX_BUF_LEN`, many AQ payload structs, capability IDs, `enum libie_adminq_opc`, `struct libie_aq_desc`, AQ flag bits, `enum libie_aq_err`, `libie_aq_raw()`, `libie_aq_str()`.
- Dependencies/integration: pure ABI/binary-tooling header; uses packed fixed-width LE types and compile-time `static_assert` size checks to match firmware layout.
- Risks/study notes: this file is highly layout-sensitive; every struct length is asserted and should be treated as wire format. The command union in `libie_aq_desc` means opcodes and payload interpretation must stay perfectly aligned.
