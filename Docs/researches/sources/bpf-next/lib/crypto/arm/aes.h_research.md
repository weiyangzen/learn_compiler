# Research: sources/bpf-next/lib/crypto/arm/aes.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/aes.h`
ARM-specific glue that binds generic AES APIs to the scalar assembly backend. `aes_preparekey_arch()` reuses the generic key expansion, while `aes_encrypt_arch()` and `aes_decrypt_arch()` call `__aes_arm_encrypt/decrypt`, falling back to a 4-byte-aligned bounce buffer when efficient unaligned access is unavailable and either input or output is misaligned. Dependencies are the assembly symbols from `aes-cipher-core.S`, generic `aes_expandkey_generic`, and config checks like `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`. Integration role is to override generic AES hooks when `CONFIG_CRYPTO_LIB_AES_ARCH` is enabled; risk is mainly in alignment-sensitive call behavior.
