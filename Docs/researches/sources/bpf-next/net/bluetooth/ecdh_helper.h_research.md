# Research: sources/bpf-next/net/bluetooth/ecdh_helper.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/ecdh_helper.h`
- Purpose: Public declarations for Bluetooth ECDH helper wrappers.
- Important symbols: prototypes for secret generation, private-key setup, public-key generation, and full keypair generation.
- Dependencies: `struct crypto_kpp`, fixed-size key buffers.
- Integration role: Shared helper header for SMP or other Bluetooth crypto consumers.
- Risks: API assumes exact buffer sizes and Bluetooth-specific endianness conventions, but the header itself does not document that beyond names.
- Study notes: Small surface area; behavior details live entirely in the `.c` file.
