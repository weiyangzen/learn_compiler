# Research: sources/bpf-next/include/uapi/linux/phonet.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/phonet.h`
Purpose: socket/protocol UAPI for the Phonet networking stack. It defines protocol numbers, socket options, ioctls, packed wire headers (`phonethdr`, `phonetmsg`), `sockaddr_pn`, and inline helpers for packing/unpacking Phonet address/object/port handles. Risks/study: address bits are split across fields (`spn_dev` carries both address and port bits), so the helper inlines are part of the real ABI discipline; packed structs and mixed-endian fields also matter for wire correctness.
