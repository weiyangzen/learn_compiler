# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_pke.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_pke.h`
Public key engine firmware ABI. It defines PKE request/response headers, request body layout, and helper macros for validity and response status extraction.

This header is consumed directly by `qat_asym_algs.c` to submit RSA/DH operations. Study notes: unlike LA/compression requests, PKE messages are flatter and function ID driven; `func_id` selection is therefore a major correctness point in higher layers.
