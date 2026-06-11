# Research: sources/bpf-next/lib/crypto/powerpc/aesp8-ppc.pl

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aesp8-ppc.pl`
Perl perlasm generator for POWER8 AES/CTR/CBC/XTS code, parameterized by `32|64` and endianness, emitting symbols such as `aes_p8_set_encrypt_key`, `aes_p8_{en,de}crypt`, `aes_p8_cbc_encrypt`, `aes_p8_ctr32_encrypt_blocks`, and XTS helpers. It depends on `ppc-xlate.pl`, VSX/VMX/PowerISA 2.07 crypto ops, and embeds endian-rewrite rules (`le?`, `be?`, `?vperm` etc.); integration risk is very high because kernel CTR intentionally diverges from upstream `ctr32` semantics and uses 128-bit counter increments (`vadduqm`), while many fast paths juggle unaligned loads/stores, ABI save/restore, and hand-managed round-key scratch on stack.
