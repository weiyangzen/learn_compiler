# Research: sources/bpf-next/arch/mips/include/asm/octeon/crypto.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/crypto.h`
Purpose: Octeon COP2 crypto-engine register access macros for MD5/SHA1/SHA256/SHA512 offload.

Important symbols/configuration:
- `octeon_crypto_enable()` / `octeon_crypto_disable()` manage COP2 access around crypto operations.
- `write_octeon_64bit_hash_dword`, `read_octeon_64bit_hash_dword`, `write_octeon_64bit_block_dword`, and `octeon_*_start` macros emit `dmtc2`/`dmfc2`.
- Separate SHA512 helpers target different COP2 register numbers.

Dependencies:
- Includes `linux/sched.h` and `asm/mipsregs.h`; relies on `struct octeon_cop2_state`, `cpu_to_be64`, and `be64_to_cpu`.

Integration role:
- Provides the low-level primitive layer for Octeon hardware hash implementations in the crypto subsystem.

Risks:
- The file visibly duplicates the SHA1/SHA256/SHA512 helper block verbatim, which is a maintenance smell and could hide accidental divergence later.
- Endianness handling is inconsistent across helpers: MD5 block/hash paths explicitly convert, while SHA1/SHA256/SHA512 start/hash helpers do not. Callers need to know the hardware contract exactly.
- These macros assume direct COP2 instruction availability and correct enable/disable bracketing.

Study notes:
- Focus first on COP2 register indices and endianness treatment; that is the real ABI here.
- The duplication suggests this header may be generated or copied from vendor sources.
