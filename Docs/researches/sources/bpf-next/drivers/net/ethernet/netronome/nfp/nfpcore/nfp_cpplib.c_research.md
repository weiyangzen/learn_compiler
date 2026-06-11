# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpplib.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpplib.c`
- Purpose: convenience library on top of the generic CPP core for scalar reads/writes, model autodetect, explicit fallback I/O, and one-shot area mapping.
- Important symbols/configuration: `nfp_cpp_readl/writel/readq/writeq()` wrap byte-buffer operations; `nfp_cpp_model_autodetect()` reads PL device ID via XPB; `nfp_cpp_explicit_read()/write()` chunk data into explicit transactions with computed byte masks; `nfp_cpp_map_area()` allocates and maps a CPP area in one call.
- Dependencies/integration: depends on `nfp_cppcore.c` APIs and transport-provided explicit ops; model autodetect uses XPB definitions from `nfp6000/nfp_xpb.h`.
- Risks: explicit accesses are limited to aligned chunks up to 128 bytes and silently rewrite `NFP_CPP_ACTION_RW` to action `0` or `1`; callers must understand that semantic conversion. Model autodetect is intentionally model-specific despite living in a generic helper file.
- Study notes: this is the pragmatic helper layer most higher-level code uses instead of touching `nfp_cpp_area` directly.
