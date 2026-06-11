# Research: sources/bpf-next/include/soc/fsl/qe/qe.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qe/qe.h`
Central QE public header. It defines clock enums, MURAM allocation APIs, PIO/pinmux interfaces, command issuing, firmware format (`struct qe_firmware`), firmware upload/query, QE buffer descriptor format, many QE register bit macros, and utility helpers for endian MMIO bit manipulation.

Dependencies span CPM, the QE memory map, OF, genalloc, and spinlocks. Integration role is the top-level common interface for QE subsystems, from firmware and MURAM to BRG, pinmux, and command transport. Risks are breadth and config-dependent stubs (`-ENOSYS`/`NULL`), plus a large amount of hardware ABI embedded in packed structs and magic command encodings. Study note: this is the hub header for the entire QE family.
