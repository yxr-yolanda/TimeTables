# TimeTables

## 文件命名格式

课程表和考试日历统一使用以下格式：

```text
学年_学期名称_日历类型.ics
```

字段规则如下：

- 学年使用 `YYYY-YYYY`，例如 `2026-2027`
- 学期名称使用 `First_Semester` 或 `Second_Semester`
- 日历类型使用 `Timetable` 或 `Exams`

示例：

```text
2026-2027_First_Semester_Timetable.ics
2026-2027_First_Semester_Exams.ics
2026-2027_Second_Semester_Timetable.ics
2026-2027_Second_Semester_Exams.ics
```

目录按学年和学期划分：

```text
2026-2027-1/
2026-2027-2/
```

当前考试日历文件为 `2026-2027_First_Semester_Exams.ics`。
