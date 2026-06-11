# Research: sources/bpf-next/arch/powerpc/sysdev/xive/native.c

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/native.c`
- Purpose: OPAL/powernv backend for the generic XIVE core. It maps IRQ ESB pages, configures sources/queues/VPs through OPAL calls, manages provisioning pages, and sets up pool virtual processors for KVM-related use.
- Important symbols/config: `xive_native_ops`, `xive_queue_shift`, `xive_pool_vps`, provisioning state (`xive_provision_size`, `xive_provision_chips`, `xive_provision_cache`), capability booleans `xive_has_single_esc` and `xive_has_save_restore`. Exported helpers include queue/VP state APIs used outside this file.
- Dependencies: OPAL interfaces such as `opal_xive_get_irq_info`, `opal_xive_set_irq_config`, `opal_xive_set_queue_info`, `opal_xive_alloc_vp_block`, `opal_xive_reset`; OF properties for queue sizes and provisioning; KVM hook `kvmppc_set_xive_tima()`.
- Integration role: fills `struct xive_ops` for `xive_core_init()`. `xive_native_init()` discovers the OPAL XIVE node, maps TIMA windows, switches firmware into exploitation mode, allocates pool VPs, and then hands control to the common layer. `xive_native_update_pending()` is the backend’s ACK implementation.
- Risks: most OPAL calls spin on `OPAL_BUSY`; a firmware issue can stall bringup/teardown. `xive_native_populate_irq_data()` maps EOI first and can leak it if trigger-page mapping fails. Provisioning is lazy and depends on firmware returning `OPAL_XIVE_PROVISIONING`; mis-sized provisioning cache/pages would fail only at runtime.
- Study notes: read `xive_native_init()` as the backend entry point, then `xive_native_configure_queue()` and `xive_native_update_pending()` to understand queue semantics and TIMA interaction. The exported VP/queue state helpers are KVM-facing surface area.
