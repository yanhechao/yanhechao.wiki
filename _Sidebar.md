```sql
select table_name,TABLE_ROWS,auto_increment from information_schema.TABLES where TABLE_SCHEMA='mysql'
order by TABLE_ROWS desc
```