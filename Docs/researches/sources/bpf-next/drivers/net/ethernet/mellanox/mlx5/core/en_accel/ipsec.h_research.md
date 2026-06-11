# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.h`
- Purpose: central type/ABI header for mlx5e IPsec offload state, attributes, counters, work items, and exported helpers.
- Important symbols: `struct mlx5_accel_esp_xfrm_attrs` is the core SA hardware description; `struct mlx5e_ipsec_sa_entry` and `struct mlx5e_ipsec_pol_entry` carry XFRM object state plus installed flow/context objects; `enum mlx5_ipsec_cap` is the capability bitmask.
- Dependencies: Linux XFRM, mlx5 device/capability headers, ASO/devcom infrastructure, `en.h`.
- Integration role: shared contract between control-plane code (`ipsec.c`), flow-steering (`ipsec_fs.c`), hardware object code (`ipsec_offload.c`), and datapath (`ipsec_rxtx.c`).
- Risks: many packed semantics are encoded in bitfields and metadata usage; object layout must stay synchronized across multiple source files; metadata handle size is limited to 24 bits.
- Study notes: header clearly separates HW stats, SW stats, SA rule objects, and FT ownership structures, which helps map control-plane versus datapath responsibilities.
