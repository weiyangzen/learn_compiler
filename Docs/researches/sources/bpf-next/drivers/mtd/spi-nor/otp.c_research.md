# Research: sources/bpf-next/drivers/mtd/spi-nor/otp.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/otp.c`
- Purpose: generic OTP/security-register support layered onto MTD user protection callbacks.
- Important symbols/config: `spi_nor_otp_read_secr()/write_secr()/erase_secr()` temporarily repurpose normal read/write/erase state to use security-register opcodes; `spi_nor_otp_lock_sr2()/spi_nor_otp_is_locked_sr2()` map OTP region locks onto SR2 bits; `spi_nor_set_mtd_otp_ops()` wires MTD `_read_user_prot_reg`, `_write_user_prot_reg`, `_lock_user_prot_reg`, etc.
- Dependencies: OTP organization/ops from `struct spi_nor_flash_parameter`, generic core locking/prep, and MTD OTP interfaces.
- Integration role: presents discontiguous per-vendor OTP regions as a contiguous MTD user-protection space.
- Risks: helper functions temporarily mutate live `nor` fields (`read_opcode`, `read_proto`, dirmap descriptors, etc.); correctness depends on full restoration on every exit path. Region math assumes OTP region length is a power of two.
- Study notes: the translation layer is important: MTD offsets are logical/contiguous, but actual SPI operations target per-region vendor addresses.
