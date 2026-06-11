# Research: sources/bpf-next/drivers/dpll/dpll_nl.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/dpll_nl.h`
Purpose: generated declarations for the DPLL generic-netlink family, policies, operation hooks, and multicast group enum. Important symbols: extern policy arrays, pre/post-doit prototypes, `dpll_nl_family`, and `DPLL_NLGRP_MONITOR`. Integration/risk: this is the compile-time contract between generated netlink description and manual implementation; stale regeneration would break build or semantic compatibility.
