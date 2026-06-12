# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-jump-4.c

## Purpose
Exercises many label and `goto` placements around variably modified typedef scopes to ensure the C front end rejects jumps that enter VM scope while still allowing jumps that stay outside it.

## Important APIs/Data Structures
Defined functions: `fd0, fd1, fd2, fd3, fd4, fd5, fd6, fd7, fd8, fd9, fd10, fd11, fd12, fd13, fd14, fd15, fd16, fd17, fd18, fd19, fd20, fd21, fd22, fd23, fd24, fd25, fd26, fd27, fd28, fd29, fd30, fd31, fd32, fd33, fd34, fd35, fd36, fd37, fd38, fd39, fd40, fd41, fd42, fd43, fd44, fd45, fd46, fd47, fd48, fd49, fd50, fd51, fd52, fd53, fd54, fd55, fd56, fd57, fd58, fd59, fd60, fd61, fd62, fd63, fd64, fd65, fd66, fd67, fd68, fd69, fd70, fd71, fd72, fd73, fd74, fd75, fd76, fd77, fd78, fd79, fd80, fd81, fd82, fd83, fd84, fd85, fd86, fd87, fd88, fd89, fd90, fd91, fd92, fd93, fd94, fd95, fd96, fd97, fd98, fd99, fd100, fd101, fd102, fd103, fd104, fd105, fd106, fd107, fd108, fd109, fd110, fd111, fd112, fd113, fd114, fd115, fd116, fd117, fd118, fd119, fd120, fd121, fd122, fd123, fd124, fd125, fd126, fd127, fd128, fd129, fd130, fd131, fd132, fd133, fd134, fd135, fd136, fd137, fd138, fd139, fd140, fd141, fd142, fd143, fd144, fd145, fd146, fd147, fd148, fd149, fd150, fd151, fd152, fd153, fd154, fd155, fd156, fd157, fd158, fd159, fd160, fd161, fd162, fd163, fd164, fd165, fd166, fd167, fd168, fd169, fd170, fd171, fd172, fd173, fd174, fd175, fd176, fd177, fd178, fd179, fd180, fd181, fd182, fd183, fd184, fd185, fd186, fd187, fd188, fd189, fd190, fd191, fd192, fd193, fd194, fd195, fd196, fd197, fd198, fd199, fd200, fd201, fd202, fd203, fd204, fd205, fd206, fd207, fd208, fd209, fd210, fd211, fd212, fd213, fd214, fd215, fd216, fd217, fd218, fd219, fd220, fd221, fd222, fd223, fd224, fd225, fd226, fd227, fd228, fd229, fd230, fd231, fd232, fd233, fd234, fd235, fd236, fd237, fd238, fd239, fd240, fd241, fd242, fd243, fd244, fd245, fd246, fd247, fd248, fd249, fd250, fd251, fd252, fd253, fd254, fd255, fd256, fd257, fd258, fd259, fd260, fd261, fd262, fd263, fd264, fd265, fd266, fd267, fd268, fd269, fd270, fd271, fd272, fd273, fd274, fd275, fd276, fd277, fd278, fd279, fd280, fd281, fd282, fd283, fd284, fd285, fd286, fd287, fd288`. The important data structures are variably modified typedefs such as `typedef int (*b)[n]` and the dense label set that maps each control-transfer position to an expected accept-or-reject outcome.

## Control Flow
The file is a compile-only matrix of many tiny functions (`fd0` onward). Each function places one `goto` source and one target label around nested VM typedef scopes; accepted cases compile cleanly, while annotated cases must raise the jump-into-scope error.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=iso9899:1999 -pedantic-errors", dg-error "jump into scope of identifier with variably modified type", dg-message "note: label '\[^\n'\]*' defined here" "note: defined" { target *-*-*, dg-message "note: '\[^\n'\]*' declared here" "note: declared" { target *-*-*`.

## Integration Points
Integrates directly with scope bookkeeping for variably modified entities in the C front end. Each annotated function ties a specific source/target label arrangement to one expected diagnostic outcome.

## Risks
These tests are brittle to wording and scope-tracking changes: a refactor that alters when VM scope begins, or how notes are phrased, can fail the test even if the language rule is still enforced.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=iso9899:1999 -pedantic-errors"`.
