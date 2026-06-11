# Research: sources/bpf-next/drivers/md/dm-verity-verify-sig.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-verify-sig.h`
- Purpose: public header for dm-verity root-hash signature verification support and its feature-gated API.
- Important symbols/configuration: option name `DM_VERITY_ROOT_HASH_VERIFICATION_OPT_SIG_KEY`; `struct dm_verity_sig_opts`; `DM_VERITY_ROOT_HASH_VERIFICATION_OPTS` is `2` when enabled, else `0`.
- Build gating: under `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`, real declarations are exposed; otherwise inline stubs disable the feature cleanly.
- Dependencies: relies on `struct dm_arg_set` and `struct dm_verity` types from included translation units rather than directly including their headers here.
- Integration role: consumed by `dm-verity-target.c` to parse optional signature-related arguments and to initialize/cleanup the signature-verification subsystem.
- Risks: minimal by itself; the main thing to track is that argument counting changes with Kconfig via `DM_VERITY_ROOT_HASH_VERIFICATION_OPTS`.
- Study notes: this header is mostly a compile-time interface switch.
