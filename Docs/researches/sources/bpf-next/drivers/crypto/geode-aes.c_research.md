# Research: sources/bpf-next/drivers/crypto/geode-aes.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/geode-aes.c`
PCI driver for AMD Geode LX AES hardware, exposing both the old single-block `cipher` API (`"aes"`) and skcipher modes `"cbc(aes)"`/`"ecb(aes)"`. Core logic centers on `_writefield`/`_readfield`, `do_crypt()`, and `geode_aes_crypt()`, with fallback handling for unsupported 192/256-bit keys via software cipher/skcipher instances and walk-based skcipher processing for multi-block data. Dependencies are PCI, MMIO, the Linux crypto API, and the register definitions in `geode-aes.h`; integration role is a simple hardware wrapper with a global MMIO base and a global spinlock serializing access. Risks are visible in the hardware limitations and architecture assumptions: only 128-bit keys are truly offloaded, operations use `virt_to_phys()` on source/destination buffers, and the global device/base model implies single-engine serialized access.
