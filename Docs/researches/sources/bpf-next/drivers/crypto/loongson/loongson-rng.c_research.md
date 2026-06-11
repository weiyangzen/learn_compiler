# Research: sources/bpf-next/drivers/crypto/loongson/loongson-rng.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/loongson/loongson-rng.c`
- Purpose: crypto RNG driver on top of the Loongson security engine.
- Important symbols: global `rng_devices` tracks all available hardware instances and whether the crypto RNG algorithm has been registered; `loongson_rng_generate()` issues repeated engine commands until `dlen` bytes are filled; `loongson_rng_seed()` writes seed material into the engine buffer; `loongson_rng_init()` picks the least-used RNG instance.
- Dependencies: `loongson_se_engine` init/command APIs from the MFD, Linux crypto RNG API, platform driver framework, and engine-owned command/data buffers.
- Integration role: exposes hardware RNG as crypto API algorithm `"stdrng"` / `"loongson_stdrng"` and multiplexes multiple devices behind one registered algorithm.
- Risks: there is no visible `.remove` path, so the global device list and crypto registration are never undone here; `loongson_rng_init()` assumes the list is non-empty once the algorithm is registered and would dereference `ctx->rng` otherwise.
- Study notes: `src`/`slen` are ignored by `generate()`, which is normal for RNG generate callbacks; seeding enforces a minimum of `SE_SEED_SIZE` bytes.
