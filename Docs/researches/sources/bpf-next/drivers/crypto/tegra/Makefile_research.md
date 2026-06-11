# Research: sources/bpf-next/drivers/crypto/tegra/Makefile

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/Makefile`
- Purpose: build manifest for the Tegra Security Engine driver.
- Important configuration:
  - Aggregates `tegra-se-key.o` and `tegra-se-main.o` into `tegra-se-objs`.
  - Adds algorithm modules through `tegra-se-y += tegra-se-aes.o` and `tegra-se-y += tegra-se-hash.o`.
  - Final object is gated by `CONFIG_CRYPTO_DEV_TEGRA`.
- Integration role: indicates a single composite driver split into transport/core (`main`), keyslot management, AES/AEAD/CMAC algorithms, and hash/HMAC algorithms.
- Study note: file split mirrors runtime responsibilities cleanly; use it as the map for reading order.
