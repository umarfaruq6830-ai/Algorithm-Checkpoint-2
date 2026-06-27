Problem 1: Sum of Distinct Elements Using Arrays
Algorithm Sum_Distinct

Declare A[100], B[100]
Declare n1, n2, i, j, sum
Declare found

Read n1
For i ← 0 to n1 - 1 Do
    Read A[i]
End For

Read n2
For i ← 0 to n2 - 1 Do
    Read B[i]
End For

sum ← 0

// Check elements of A
For i ← 0 to n1 - 1 Do
    found ← False

    For j ← 0 to n2 - 1 Do
        If A[i] = B[j] Then
            found ← True
        End If
    End For

    If found = False Then
        sum ← sum + A[i]
    End If
End For

// Check elements of B
For i ← 0 to n2 - 1 Do
    found ← False

    For j ← 0 to n1 - 1 Do
        If B[i] = A[j] Then
            found ← True
        End If
    End For

    If found = False Then
        sum ← sum + B[i]
    End If
End For

Print "Sum =", sum

End Algorithm


Problem 2(a): Procedure
Procedure dot_product(v1[], v2[], n, ByRef ps)

Declare i

ps ← 0

For i ← 0 to n - 1 Do
    ps ← ps + (v1[i] * v2[i])
End For

End Procedure



Algorithm to Test Orthogonality
Algorithm Orthogonal_Vectors

Declare n, m, i
Declare ps
Declare v1[100], v2[100]

Read m

For i ← 1 to m Do

    Read n

    For j ← 0 to n - 1 Do
        Read v1[j]
    End For

    For j ← 0 to n - 1 Do
        Read v2[j]
    End For

    Call dot_product(v1, v2, n, ps)

    If ps = 0 Then
        Print "Orthogonal"
    Else
        Print "Not Orthogonal"
    End If

End For

End Algorithm




Using a Function Instead of a Procedure
Function dot_product(v1[], v2[], n)

Declare ps, i

ps ← 0

For i ← 0 to n - 1 Do
    ps ← ps + (v1[i] * v2[i])
End For

Return ps

End Function



Algorithm Orthogonal_Function

Declare ps

ps ← dot_product(v1, v2, n)

If ps = 0 Then
    Print "Orthogonal"
Else
    Print "Not Orthogonal"
End If

End Algorithm