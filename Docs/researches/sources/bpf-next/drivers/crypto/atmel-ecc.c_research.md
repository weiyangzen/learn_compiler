# Research: sources/bpf-next/drivers/crypto/atmel-ecc.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-ecc.c`
- Purpose: crypto `kpp` driver that exposes hardware-backed `ecdh-nist-p256` using an Atmel/Microchip secure element over I2C, with software fallback for unsupported cases.
- Important symbols/configuration: `atmel_ecdh_ctx` stores bound I2C client, fallback tfm, generated public key, curve id, and a fallback flag; `set_secret()` generates a device-held private key when `params.key_size == 0`, otherwise routes to fallback; `compute_shared_secret()` enqueues asynchronous I2C work.
- Dependencies: Linux `kpp`/`ecdh` APIs, `atmel-i2c.h` command helpers and workqueue transport, I2C driver core.
- Integration role: registers one `kpp_alg` on each probed secure-element client and load-balances tfm allocation across all available I2C devices via `driver_data.i2c_client_list`.
- Risks: `remove()` cannot prevent unbind while tfms are active and explicitly warns about expected memory corruption if that happens; only NIST P-256 and device-generated private keys use hardware, so caller behavior affects whether secrets ever leave the secure element; public key storage is caller-visible shared state and the comments warn against calling `set_secret()` concurrently with active operations.
- Study notes: the driver is intentionally thin because most device transport, framing, and serialization live in `atmel-i2c.c`; this file’s main logic is policy selection between secure-element and software ECDH.
