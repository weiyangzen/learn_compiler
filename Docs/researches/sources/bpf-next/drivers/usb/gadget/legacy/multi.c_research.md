# Research: sources/bpf-next/drivers/usb/gadget/legacy/multi.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/multi.c`
- Purpose: legacy multifunction composite gadget combining serial ACM, storage, and either CDC ECM and/or RNDIS networking into one device with multiple configurations.
- Important symbols/config: `device_desc` uses composite/MISC class codes; configuration numbers are conditionally compiled (`MULTI_RNDIS_CONFIG_NUM`, `MULTI_CDC_CONFIG_NUM`); storage setup mirrors `g_mass_storage` via `fsg_mod_data` and `fsg_num_buffers`.
- Dependencies/integration: pulls in `u_serial`, `u_ecm`, optional `u_rndis`/`rndis`, `u_ether`, and `f_mass_storage`; `multi_bind()` creates function instances, optionally shares one netdev between ECM and RNDIS, allocates strings/OTG descriptors, and registers the compiled-in configurations.
- Risks: many global `fi_*`/`f_*` pointers and split cleanup labels make lifetime handling easy to get wrong; dual ECM+RNDIS mode has special shared-netdev behavior that is non-obvious; compiled behavior changes materially with `CONFIG_USB_G_MULTI_CDC` and `CONFIG_USB_G_MULTI_RNDIS`.
- Study notes: read `multi_bind()` first, then `rndis_do_config()`/`cdc_do_config()` to see per-configuration function composition and error unwinding.
