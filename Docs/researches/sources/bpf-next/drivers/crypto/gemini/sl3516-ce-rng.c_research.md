# Research: sources/bpf-next/drivers/crypto/gemini/sl3516-ce-rng.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/gemini/sl3516-ce-rng.c`
Minimal hwrng front-end for the SL3516 engine. `sl3516_ce_rng_read()` runtime-resumes the device, repeatedly reads `IPSEC_RAND_NUM_REG` in 32-bit chunks, updates optional debug counters, and the register/unregister helpers attach it to the hw_random subsystem with quality `700`. Dependencies are PM runtime, `hwrng`, and `sl3516_ce_dev` from `sl3516-ce.h`; integration role is separate from the crypto API skcipher registration and hangs off the same engine device. Risk is low but notable: it reads blindly in 4-byte increments with no explicit hardware-ready handshake visible here.
