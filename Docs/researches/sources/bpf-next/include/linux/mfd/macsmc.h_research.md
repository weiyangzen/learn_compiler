# Research: sources/bpf-next/include/linux/mfd/macsmc.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/macsmc.h`
- Purpose: core API for Apple SMC access on Apple Silicon, including key encoding, boot state, shared device state, and typed read/write helpers.
- Important symbols: `smc_key`, `SMC_KEY()`/`_SMC_KEY()` for FourCC packing, `struct apple_smc_key_info`, `enum apple_smc_boot_stage`, `struct apple_smc`, and exported APIs `apple_smc_read/write/rw/get_key_*`.
- Dependencies: `linux/soc/apple/rtkit.h` and standard kernel sync primitives/types implied by the struct (`completion`, `mutex`, `spinlock_t`, notifier head, I/O memory).
- Integration role: child drivers can discover keys, query metadata, and issue typed SMC transactions; atomic mode explicitly supports shutdown/reboot paths where sleeping is forbidden.
- Risks/study notes: `APPLE_SMC_TYPE_OPS()` assumes low-level read/rw returns byte counts, not just `0/-errno`; atomic mode disables all other functions per comment, so callers must serialize carefully; key ordering/endian comments are crucial because the API intentionally treats FourCCs as natural-order `u32`.
