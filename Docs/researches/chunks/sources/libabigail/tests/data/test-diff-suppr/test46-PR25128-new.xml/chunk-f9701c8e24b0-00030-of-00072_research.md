## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is generated ABI XML, not handwritten implementation. It records 64-bit C ABI declarations from an Android/common kernel build for libabigail diff/suppression testing. The visible slice starts mid-`lib/zstd/compress.c` type data and continues through many `abi-instr` translation units.

Important visible ABI areas:

- `lib/zstd/compress.c`: exposes ZSTD compression context/dictionary/stream structs and APIs such as `ZSTD_initCCtx`, `ZSTD_compressBegin*`, `ZSTD_compress*`, `ZSTD_initCDict`, `ZSTD_initCStream`, `ZSTD_compressStream`, `ZSTD_flushStream`, `ZSTD_endStream`, and parameter helpers. Internal structs like `ZSTD_CStream_s`, `ZSTD_CDict_s`, `seqDef_s`, `ZSTD_optimal_t`, and stage enums are ABI-described with exact sizes and offsets.
- `lib/zstd/decompress.c`: exposes large decompression state layouts including `ZSTD_DCtx_s`, `ZSTD_DDict_s`, `ZSTD_DStream_s`, entropy tables, frame params, stream stages, dictionary APIs, frame-size helpers, block APIs, and streaming decompression entry points.
- `lib/xz/xz_dec_stream.c`: captures XZ decoder state `xz_dec`, `xz_buf`, stream/check/mode enums, and public APIs `xz_dec_init`, `xz_dec_run`, `xz_dec_reset`, `xz_dec_end`.
- Kernel library helpers are represented by exported symbols from `textsearch.c`, `percpu_counter.c`, `nlattr.c`, `checksum.c`, `cpu_rmap.c`, `dynamic_queue_limits.c`, `glob.c`, `sg_pool.c`, `asn1_decoder.c`, `oid_registry.c`, `ucs2_string.c`, `sbitmap.c`, and user-copy string helpers.
- MPI support appears through `gcry_mpi`/`MPI` layout and exported functions from `mpicoder.c`, `mpi-bit.c`, `mpi-cmp.c`, `mpi-pow.c`, and `mpiutil.c`.
- Driver framework ABI appears for `drivers/phy/phy-core.c`, including `phy`, `phy_ops`, `phy_provider`, `phy_configure_opts`, `phy_mode`, MIPI D-PHY options, and many exported lifecycle/getter/provider functions.
- The chunk ends inside `drivers/pinctrl/core.c` ABI declarations, showing `pinctrl_dev`, `pinctrl_desc`, `pinctrl_ops`, pin maps, pin config structures, and related function-pointer shapes, but not the full file section.

Dependencies are encoded as type references into Linux kernel headers and adjacent implementation files, for example `include/linux/zstd.h`, `lib/zstd/*`, `include/linux/xz.h`, `include/linux/textsearch.h`, `include/linux/mpi.h`, `include/linux/phy/phy.h`, and `include/linux/pinctrl/*`. Many declarations rely on prior `type-id-*` definitions outside this chunk, so some primitive or shared kernel types are only visible by reference.

Integration role: this file acts as a fixed ABI corpus for libabigail tests. The exact symbol names, struct sizes, field offsets, enum values, pointer qualifications, source paths, and line numbers are the meaningful test data. It lets the diff/suppression machinery compare kernel ABI changes without compiling these sources during the test.

Risks and study notes:

- Treat `type-id-*` values, layout offsets, sizes, and `elf-symbol-id` attributes as test-sensitive data.
- The chunk is partial; do not assume missing fields or declarations outside the visible range.
- Large private-looking structs are still ABI-described here because the corpus records debug/type information, not just stable public C headers.
- Source paths are absolute build paths under `/ws/android/kernel/aosp/common-mainline/common`, which may be intentional fixture data.
- Manual edits are risky: a small offset, enum, or function prototype change can alter expected ABI diff behavior.
