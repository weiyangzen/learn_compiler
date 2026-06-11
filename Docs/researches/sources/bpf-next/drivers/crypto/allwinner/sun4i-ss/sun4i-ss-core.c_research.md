# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-core.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-core.c`
- Purpose: Probe/remove, PM, algorithm template definition, and CryptoAPI registration for the Sun4i SS engine.
- Important symbols/config: `ss_algs[]` declares MD5/SHA1, AES/DES/3DES ECB/CBC, and optional RNG templates; `ss_variant` currently only captures SHA1 endianness differences; runtime PM uses autosuspend and keeps hardware powered only while TFMs exist.
- Dependencies: clocks, reset control, MMIO, OF match data, runtime PM, CryptoAPI registration helpers, optional debugfs.
- Integration role: `sun4i_ss_probe()` maps resources, validates clocks, initializes PM, reads a “Die ID”, binds `ss` into each template, registers algorithms, and creates debugfs stats.
- Risks/study notes: `ss_algs` is a static global array with per-instance `ss` pointers and stats, so the code appears oriented toward a single device instance; error-unwind logic is manual but straightforward; removal unregisters algorithms and disables PM but visible code does not remove debugfs entries.
