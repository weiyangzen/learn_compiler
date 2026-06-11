# Research: sources/bpf-next/drivers/crypto/atmel-sha204a.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-sha204a.c`
- Purpose: I2C driver for ATSHA204/A devices providing a low-quality hardware RNG interface and a sysfs OTP dump view, built on the shared `atmel-i2c` transport.
- Important symbols/configuration: `atmel_sha204a_rng_read()` supports blocking and single-in-flight nonblocking reads; `otp_show()` iterates the entire 64-byte OTP zone via repeated 4-byte reads and exposes it under sysfs group `atsha204a/otp`; RNG quality is explicitly set to `1`.
- Dependencies: hwrng API, sysfs, I2C core, workqueues, `atmel-i2c.h`.
- Integration role: a second user of the shared secure-element transport layer, separate from the ECC KPP driver, oriented around entropy and device inspection rather than crypto transforms.
- Risks: nonblocking RNG path stores pending work in `rng->priv`, which is manually freed on remove; entropy quality is intentionally very low per the cited cryptography review; OTP contents are exposed verbatim to userspace.
- Study notes: unlike `atmel-ecc.c`, this driver does not register a crypto algorithm; it is a miscellaneous hardware-service wrapper around the same command/response transport.
