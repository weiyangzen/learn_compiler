# Research: sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.h

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.h`
- Purpose: public header for the platform-glue helpers and `struct ufs_host_params`.
- Important symbols/config: `struct ufs_host_params` carries preferred PWM/HS gears, lane counts, power modes, HS rate, and desired working mode; exported helpers cover negotiation, default initialization, DT gear-limit parsing, and platform init/remove.
- Dependencies: UFS core types and platform device declarations.
- Integration role: used by vendor UFS drivers such as Qualcomm to store policy and delegate negotiation to common code.
- Risks: semantic split between “host maximum”, “host preference”, and DT-imposed limits is subtle; callers must keep struct fields synchronized with HBA capabilities.
- Study notes: use this as the contract for any vendor `negotiate_pwr_mode` implementation.
