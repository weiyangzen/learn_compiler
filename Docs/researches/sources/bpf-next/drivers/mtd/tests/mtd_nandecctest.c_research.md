# Research: sources/bpf-next/drivers/mtd/tests/mtd_nandecctest.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/tests/mtd_nandecctest.c`
- Purpose: self-contained test module for software Hamming NAND ECC correction/detection logic, without touching a real MTD device.
- Important symbols: `struct nand_ecc_test` pairs corruption generators with verification functions; helper pairs inject single/double-bit errors into data or ECC; `nand_ecc_test_run()` executes the test matrix for 256-byte and 512-byte blocks.
- Dependencies: compiled behavior is gated by `CONFIG_MTD_RAW_NAND`; uses `linux/mtd/nand-ecc-sw-hamming.h` and the local `mtd_test_relax()` helper.
- Integration role: validates ECC library semantics rather than driver I/O. It checks expected return codes: `0` for no error, `1` for correctable single-bit error, `-EBADMSG` for uncorrectable cases.
- Risks: randomized corruption means failures are data-dependent, though the test space is still bounded. Big-endian handling is explicit via `__change_bit_le`, which is a notable portability detail.
- Study notes: this file is a clean reference for expected software-Hamming API contracts and for the significance of “smart media order” via `CONFIG_MTD_NAND_ECC_SW_HAMMING_SMC`.
