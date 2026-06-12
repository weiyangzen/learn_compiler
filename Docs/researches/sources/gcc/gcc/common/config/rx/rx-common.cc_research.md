# Research: sources/gcc/gcc/common/config/rx/rx-common.cc

**Purpose**  
Implements Renesas RX common option validation and feature normalization, especially around register ranges, constant sizes, CPU families, and FPU availability.

**Important APIs/Data Structures**  
`rx_handle_option` validates `-mint-register=` and `-mmax-constant-size=` ranges, marks RX100/RX200 CPUs as `MASK_NO_USE_FPU`, and emits diagnostics if `-fpu` is requested on those CPUs. The file also forces SJLJ unwinding through `TARGET_EXCEPT_UNWIND_INFO`.

**Control Flow**  
Decoded options are inspected in a `switch`. Some cases return boolean validation results directly; others mutate flags or emit `error_at` while still returning success to keep generic option handling moving.

**Dependencies**  
Uses diagnostic support, RX CPU enums such as `RX100` and `RX200`, and target flags from shared headers.

**Integration Points**  
Normalizes option state before backend-specific override code runs, and publishes the common unwind choice and option hook through `targetm_common`.

**Risks**  
The file mixes validation and warning/error policy without always returning `false`, so callers rely on GCC's diagnostic machinery rather than hard rejection. CPU/FPU coupling must stay aligned with backend hardware modeling.

**Test/Build Signals**  
Signals include diagnostics for out-of-range numeric options and FPU use on unsupported CPUs, plus backend tests confirming FPU-related mask state for RX100/RX200.
