# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c.h

Source group: `group-000778-458c3acf7101`
Grouped report: `Docs/researches/groups/group-000778-458c3acf7101_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c.h`
- Purpose: public interface declaration for L2 cache control, performance counting, locking, flushing, and geometry queries.
- Important symbols: cache geometry macros (`CVMX_L2C_IDX_ADDR_SHIFT`, `CVMX_L2C_IDX_MASK`, aliasing helpers), `union cvmx_l2c_tag`, `enum cvmx_l2c_event`, `enum cvmx_l2c_tad_event`, and function declarations such as `cvmx_l2c_config_perf`, `cvmx_l2c_lock_line`, `cvmx_l2c_flush`, and `cvmx_l2c_get_num_assoc`.
- Dependencies: includes `uapi/asm/bitfield.h`; concrete implementations are not present here. The deprecated wrapper `cvmx_get_l2c_tag()` preserves older call sites.
- Integration role: API layer above the raw `*-defs.h` register maps. Other code can depend on stable L2C operations without knowing register encodings.
- Risks: many operations are documented as single-core-only because they use debug features; callers must honor that manually. Deprecated macros and wrappers keep compatibility but can preserve outdated usage patterns. Geometry macros depend on runtime functions, so they are not constant expressions.
- Study notes: comments are valuable here because implementations are absent. In particular, partition-mask semantics are inverted from many APIs: `0` means a way may be evicted, `1` means blocked/reserved.
