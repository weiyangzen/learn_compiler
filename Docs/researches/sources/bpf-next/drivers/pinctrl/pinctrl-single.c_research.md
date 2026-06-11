# Research: sources/bpf-next/drivers/pinctrl/pinctrl-single.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-single.c`
- Generic DT-driven pinctrl/pinmux driver for “one register per pin” controllers, with optional packed `bit-per-mux`, optional pinconf support, optional wake/IRQ support, and optional suspend context save/restore.
- Core state is in `struct pcs_device`: mapped register window, width-dependent `read`/`write` callbacks, mux mask/shift metadata, pin table, GPIO-function ranges, IRQ domain/chip, and feature flags (`PCS_FEAT_PINCONF`, `PCS_FEAT_IRQ`, `PCS_CONTEXT_LOSS_OFF`, shared-IRQ quirk).
- DT integration is centered on `pcs_dt_node_to_map()`, which parses either `pinctrl-single,pins` or `pinctrl-single,bits`; `pcs_parse_pinconf()` additionally recognizes vendor pinconf properties like `pinctrl-single,drive-strength`, `...bias-pullup`, `...input-schmitt-enable`.
- Registration path: `pcs_probe()` reads `pinctrl-single,register-width`, optional `...function-mask`, `...function-off`, `...bit-per-mux`, allocates a synthetic pin table, registers with the generic pinctrl/pinmux helpers, then enables optional GPIO-range and IRQ handling.
- IRQ integration is data-driven by `pcs_soc_data` and `pcs_of_match[]`; the driver can either chain a dedicated parent IRQ or share one IRQ across instances, using an `irq_domain` whose hwirq is the register offset.
- Risks/study notes: register access is only wired for 8/16/32-bit widths in `probe()` even though suspend helpers contain 64-bit cases; several direct register updates (`pcs_request_gpio()`, pinconf paths) are not lock-protected like `pcs_set_mux()` is; the legacy `#pinctrl-cells` quirk mutates the OF node at runtime and is compatibility glue, not a clean long-term model.
