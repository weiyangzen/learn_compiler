# Research: sources/bpf-next/drivers/clk/tegra/clk.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk.c`
- Purpose: Shared Tegra clock infrastructure: clock-array allocation, peripheral reset controller, suspend/resume context for peripheral enable/reset banks, DT provider installation, clkdev registration, and global init-table application hook.
- Important symbols/config:
  - Global `tegra_cpu_car_ops` pointer defaults to dummy ops and is overridden by SoC drivers.
  - `periph_regs[]` maps enable/reset MMIO offsets for clock banks L/H/U/V/W/X/Y.
  - `tegra_clk_init()` allocates `periph_clk_enb_refcnt`, clock array, and PM suspend context.
  - `tegra_add_of_provider()` finalizes missing entries as `ERR_PTR(-EINVAL)`, installs the DT clock provider, and registers the reset controller.
- Dependencies:
  - CCF, clkdev, reset framework, DT core, runtime PM, Tegra fuse/chipid read helper (`tegra_read_chipid()`), and SoC-specific callbacks provided via globals.
- Integration role:
  - Reset controller:
    - `tegra_clk_rst_assert/deassert/reset()` handle banked peripheral resets and optional SoC-specific “special resets”.
    - Peripheral reset assert flushes APB side effects via `tegra_read_chipid()`.
  - Clock infrastructure:
    - `tegra_init_from_table()` applies parent/rate/enable policy to a `struct tegra_clk_init_table`.
    - `tegra_register_devclks()` exposes clocks through clkdev, plus debug aliases under `"tegra-clk-debug"`.
    - `tegra_clk_dev_register()` can create platform devices for runtime-PM-backed clock providers by matching child DT nodes.
- Risks:
  - Heavy global state (`clk_base`, `clks`, `clk_num`, reset callbacks) means only one Tegra CAR instance is assumed.
  - `tegra_add_of_provider()` converts NULL entries to hard error pointers, which is useful for diagnostics but means downstream code must not treat missing clocks as NULL.
  - `tegra_clk_dev_register()` creates child platform devices opportunistically; availability depends on DT node names matching clock names after `_` to `-` replacement.
  - Reset IDs past `periph_banks * 32` are passed directly to special-reset handlers without local rebasing, so handler contracts must match this numbering.
- Study notes:
  - `tegra_clocks_apply_init_table()` is an `arch_initcall` indirection point; SoC drivers can populate `tegra_clk_apply_init_table` during early init.
  - Suspend/resume restores peripheral enable state, waits, then restores reset state; comments explain the ordering and propagation delays.
  - `tegra_lookup_dt_id()` is a convenience bridge between SoC-local `tegra_clk[]` presence tables and the shared `clks[]` array.
