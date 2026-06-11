# Research: sources/bpf-next/drivers/clk/rockchip/softrst.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/softrst.c`
Purpose: generic Rockchip software-reset controller implementation.

- Important symbols: `struct rockchip_softrst` stores the lookup table, register base, geometry, flags, and lock; `rockchip_softrst_assert()` and `rockchip_softrst_deassert()` perform the writes; `rockchip_register_softrst_lut()` allocates and registers the controller.
- Configuration/mechanics: supports two write modes. With `ROCKCHIP_SOFTRST_HIWORD_MASK`, each register controls 16 resets and writes upper-half mask bits; otherwise it does locked read-modify-write with 32 resets per register.
- Dependencies: kernel reset-controller framework and Rockchip table setup from the SoC-specific `rst-*.c` files.
- Integration role: this is the common execution engine behind all Rockchip reset lookup tables in this subset.
- Risks: there is no explicit bounds check on `id` before indexing `lut` or computing the bank, so correctness relies on DT bindings and table size. Lookup-table holes map to zero because the code treats all entries as valid numeric indices.
- Study notes: the `num_per_reg` switch explains why the SoC tables encode `reg * 16 + bit` for hiword-mask hardware.
