# Research: sources/bpf-next/drivers/net/ppp/bsd_comp.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/bsd_comp.c`
Purpose: PPP “BSD-Compress” implementation, adapted from BSD LZW-style compression for packetized PPP streams.

Important symbols/configuration:
- `struct bsd_db` holds compressor/decompressor state: dictionary sizing, ratio accounting, sequence number, stats, optional decode lengths.
- `struct bsd_dict` is the hash/dictionary entry layout, with endian-sensitive packed prefix/suffix access.
- `bsd_alloc()` validates CCP options and sizes tables by negotiated code width (`9..15` bits).
- `bsd_compress()` and `bsd_decompress()` implement the packet-oriented coder/decoder.
- `ppp_bsd_compress` is the registration object consumed by `ppp_generic`.

Dependencies:
- PPP compression ABI in `linux/ppp-comp.h` and `linux/ppp_defs.h`.
- Runtime registration hooks `ppp_register_compressor()` / `ppp_unregister_compressor()` provided by `ppp_generic.c`.
- `vmalloc` for large tables.

Integration role:
- Loaded as a compressor module keyed by `CI_BSD_COMPRESS`.
- Generic PPP allocates and initializes it via CCP negotiation and then calls `compress`, `decompress`, `incomp`, and stats/reset hooks.

Risks:
- Stateful dictionary synchronization is strict; sequence mismatch or malformed codes become `DECOMP_ERROR`/`DECOMP_FATALERROR`.
- Large, pointer-heavy dictionary logic with manual hash invalidation is subtle and easy to break.
- Endianness assumptions are embedded in `struct bsd_dict` and packet length/ratio math.

Study notes:
- `bsd_check()` is the policy center for dictionary resets.
- Compression and decompression both update shared-style dictionary/hash structures; compare their “allocate new code” blocks together.
- Uncompressed packets still matter: `bsd_incomp()` feeds them back through compressor logic to keep dictionaries aligned.
