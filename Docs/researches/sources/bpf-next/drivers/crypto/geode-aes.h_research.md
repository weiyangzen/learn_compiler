# Research: sources/bpf-next/drivers/crypto/geode-aes.h

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/geode-aes.h`
Header for the Geode AES driver defining mode/direction flags, register offsets, timeout constants, and `struct geode_aes_tfm_ctx`. Important symbols are the `AES_CTRL_*` bits, interrupt/status flags, and the union holding either fallback cipher or fallback skcipher objects alongside the 128-bit hardware key buffer. Integration-wise this is a small hardware contract header shared only by `geode-aes.c`. Study note: the struct layout makes the driver’s capability split explicit: native hardware state is fixed at AES-128, while larger keys are intentionally delegated to fallback implementations.
