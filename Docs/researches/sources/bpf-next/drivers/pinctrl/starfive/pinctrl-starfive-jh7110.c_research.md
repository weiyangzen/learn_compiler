# Research: sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.c`
- Shared JH7110 pinctrl/GPIO/IRQ core used by both SYS and AON variants. It handles DT-to-map conversion, generic pinmux plumbing, pad configuration, gpiochip registration, IRQ chip behavior, and suspend/resume register save-restore.
- Key abstractions:
  - Packed DT `pinmux` layout unpacked by `jh7110_pinmux_*()` into `din`, `dout`, `doen`, `function`, and `pin`.
  - `struct jh7110_pinctrl_soc_info` supplies controller-specific register layout and callbacks from OF match data.
  - `jh7110_set_gpiomux()` is the shared low-level GPIO mux writer used by SYS/AON callbacks.
- Pinctrl path:
  - `jh7110_dt_node_to_map()` dynamically creates generic groups/functions from DT child nodes containing `pinmux`.
  - `jh7110_set_mux()` iterates a group’s stored `pinmux` data and dispatches to `info->jh7110_set_one_pin_mux`.
- Pinconf path:
  - Works only when `info->jh7110_get_padcfg_base` returns a valid region.
  - Supports generic bias, drive strength, input enable, Schmitt, and slew rate using compact JH7110 padcfg bits.
- GPIO path:
  - Direction helpers also keep padcfg state in sync.
  - `gc.ngpio` is supplied by the controller descriptor, so the same core supports 4-pin AON and 64-pin SYS.
- IRQ path:
  - Generic immutable `irq_chip`, per-controller register bases from `info->irq_reg`, chained-parent model, and hardware init callback.
  - `irq_ack`/`irq_mask_ack` clear latched status by read-modify-write patterns on controller `IC` registers.
- Probe/suspend integration:
  - `jh7110_pinctrl_probe()` acquires reset/optional clock, deasserts reset, builds a dynamic `pinctrl_desc`, registers gpiochip + IRQ domain, then enables pinctrl.
  - Sleep ops snapshot `nsaved_regs` 32-bit registers and restore them on resume.
- Risks:
  - `jh7110_pinconf_get()` returns `0` rather than an error when padcfg is unavailable, which can look like success with no data.
  - `jh7110_irq_set_type()` uses opposite polarity conventions for high/low level compared with JH7100 comments; correctness depends on JH7110 hardware semantics.
  - Dynamic group/function creation means repeated DT parsing assumptions must match generic pinctrl object lifetime.
- Study notes: this is the central file for JH7110 behavior; the `...-sys.c` and `...-aon.c` files are mostly hardware descriptor/callback providers.
